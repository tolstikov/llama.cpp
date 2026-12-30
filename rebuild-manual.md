# Rebuild manual: llama-server from the logperch worktree -> /opt/llama.cpp/hip

Step-by-step rebuild and deployment of the llama-server used by llama-swap (model
qwen4-uncens-q4, port 5807). Verified against the tree state of 25-12-2025: branch logperch
merged into the fork master (bd3fd05f3), build-hip incremental build working, llama-swap
management API on :8080, /opt/llama.cpp/hip/bin owned by tolstikov (no sudo needed).

Paths:

- source worktree: /home/tolstikov/orca/workspaces/llama.cpp/logperch
- build dir:       <worktree>/build-hip (gfx1151, Makefile generator, ccache)
- deployed tree:   /opt/llama.cpp/hip/bin (flat layout: binaries + versioned .so + symlinks)
- llama-swap:      /opt/llama-swap/llama-swap -config ~/.config/llama-swap/config.yaml -watch-config
- ROCm runtime:    /home/tolstikov/rocm-local (LD_LIBRARY_PATH already set in the llama-swap
                   config env for each model; the binaries' RUNPATH misses transitive deps)

## 1. Update the branch (optional but recommended)

The deployed build comes from the worktree checkout. logperch can fast-forward to the merged
master, which adds upstream commits on top of the 4 perf commits:

```sh
cd /home/tolstikov/orca/workspaces/llama.cpp/logperch
git fetch origin
git merge --ff-only origin/master      # logperch -> bd3fd05f3
```

Skipping this deploys exactly the merged perf commits without the upstream fixes (gemma4,
opencl, sycl, server - none of them touch this server's hot path).

## 2. Rebuild

Incremental (CMakeCache already configured):

```sh
cmake --build build-hip -j 32
```

Fresh configure, if ever needed. A bare `cmake -B build-hip -DGGML_HIP=ON ...` fails with
"Failed to find ROCm root directory": /opt/rocm on this machine is a partial tree (etc + usr,
no bin/), so CMake's auto-detection finds no usable ROCm, and the HIP toolchain lives in
/home/tolstikov/rocm-local. Pass the hints explicitly (these reproduce the existing cache):

```sh
cmake -B build-hip \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_HIP=ON -DGPU_TARGETS=gfx1151 \
  -DGGML_CUDA_FA=ON -DGGML_CUDA_GRAPHS=ON -DGGML_NATIVE=ON \
  -DBUILD_SHARED_LIBS=ON \
  -DGGML_CPU_REPACK=ON -DGGML_LLAMAFILE=ON \
  -DGGML_HIP_GRAPHS=ON -DGGML_HIP_NO_VMM=ON -DGGML_HIP_MMQ_MFMA=ON \
  -DCMAKE_C_COMPILER=/usr/bin/gcc -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
  -DCMAKE_HIP_COMPILER=/home/tolstikov/rocm-local/usr/bin/clang++-21 \
  -DCMAKE_PREFIX_PATH="/home/tolstikov/rocm-local/usr;/home/tolstikov/rocm-local/usr/lib/x86_64-linux-gnu/cmake" \
  -DCMAKE_HIP_FLAGS="--rocm-path=/home/tolstikov/rocm-local/usr --rocm-device-lib-path=/home/tolstikov/rocm-local/usr/lib/llvm-21/lib/clang/21/amdgcn/bitcode -isystem /home/tolstikov/rocm-local/usr/include -L/home/tolstikov/rocm-local/usr/lib/x86_64-linux-gnu"
cmake --build build-hip -j 32
```

Notes:
- If build-hip/CMakeCache.txt still exists, no configure is needed at all - just
  `cmake --build build-hip -j 32`.
- The authoritative record of the original flags is build-hip/CMakeCache.txt:
  CMAKE_HIP_COMPILER, CMAKE_HIP_FLAGS, CMAKE_PREFIX_PATH, GPU_TARGETS and the GGML_* entries.
- Host compilers are system gcc/g++; only the HIP side uses rocm-local clang++-21.

Expected: exit 0. build-hip/bin gets llama-server, llama-cli and the libggml*/libllama* .so
files with the same layout as /opt/llama.cpp/hip/bin. build-hip/bin additionally has two test
binaries (test-gguf-model-data, test-quant-type-selection) - harmless, they just get copied.

## 3. Back up the deployed tree

```sh
cp -a /opt/llama.cpp/hip/bin /opt/llama.cpp/hip/bin.bak-$(date +%F)
```

## 4. Deploy

```sh
rsync -a build-hip/bin/ /opt/llama.cpp/hip/bin/
```

-a preserves the .so symlink chains. Nothing exists in /opt that build-hip/bin lacks, so no
--delete is needed (with --delete only the two test binaries would ever be touched).

## 5. Restart through llama-swap

```sh
curl -X POST http://127.0.0.1:8080/restart/qwen4-uncens-q4
```

The model reloads (~36 GiB from /mnt/data, takes a while). Fallback if the API misbehaves:

```sh
pkill -f llama-server     # then any request to :5807 makes llama-swap respawn it
```

## 6. Verify

```sh
# wait until ready
watch -n5 'curl -s http://127.0.0.1:5807/health'

# build info + slot state
curl -s http://127.0.0.1:5807/props | head -40
```

Check items:

- MTP auto-detect: the startup log must contain
  `auto-detected speculative type 'mtp' from the model GGUF metadata`
  (llama-dash Logs viewer via :8080, or llama-swap's stdout). With speculative tracing on you
  also get `draft h rows chained on the device: yes`.
- Perf: compare generation t/s against the pre-restart baseline (llama-dash or a fixed
  completion request). No benchmark numbers were recorded before the change - capture the new
  baseline now.
- HC-MLP fusion attribution (optional): a one-off rebuild with -DGGML_CUDA_DEBUG=ON logs the
  fused node groups ("nodes_fused: ...") for the HC down projection chains.

## Rollback

```sh
rsync -a --delete /opt/llama.cpp/hip/bin.bak-$(date +%F)/ /opt/llama.cpp/hip/bin/
curl -X POST http://127.0.0.1:8080/restart/qwen4-uncens-q4
```

Per-commit revert paths in source: the HC-MLP fusion is self-contained in
`b7fc9aa4b cuda : fuse the HC down projection matmul chain` (revert alone is clean); the
graph-capture default is `c9874708d` (env GGML_CUDA_GRAPH_CHUNK_SIZE=512 restores the old
behavior without a rebuild); draft_rows lives in `e8669b4c3` (only active with MTP on).

## Notes

- The running server maps /opt/llama.cpp/hip files while build-hip writes its own tree, so an
  in-flight server never blocks the link step (no ETXTBSY); only step 4/5 touch the live tree,
  and step 5 restarts the process anyway.
- llama-swap watches the config (-watch-config); editing config.yaml needs no restart, but a
  changed cmd path does need /restart/<key> for the running model.
- gh CLI: 2.108.0 at ~/.local/bin/gh (release tarball install, no sudo). Unauthenticated as of
  25-12-2025; `gh auth login -h github.com -p ssh -w` + the code at github.com/login/device
  whenever API access is wanted.
- Full work log and PR body: /mnt/data/projects/llama.cpp/25-12-2025-update.md
# Frequently Asked Questions❓

- I met this error while loading Fugit2, `failed to source .../fugit2.nvim/plugin/fugit2.lua`, or `vim/_editor.lua:0: nvim_exec2()`.
  - You can edit "LD_LIBRARY_PATH" to include path which contains "libgit2" or set correct `libgit2_path` for your machine [guide](https://github.com/SuperBo/fugit2.nvim/wiki/%F0%9F%93%A6-Installation#libgit2).
- I met error `[Fugit2] Can't read index from repo, -1` while opening Fugit2, Fugit2Diff?
  - Try to upgrade your libgit2 to >= 1.8.0 or set your repo config `feature.manyFiles = false`. For your information [Issue48](https://github.com/SuperBo/fugit2.nvim/issues/48), [Issue6531](https://github.com/libgit2/libgit2/issues/6531).

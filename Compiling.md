### Compiling edlib.cpp locally

On the `cpp` branch, we have copied `edlib.cpp` and `.h` next to `edlib.nim`, and we let `nim` call the C++ compiler on them, using the `cpp` backend.

The key is to provide a way to find the `.h` file after the `.cpp` file is copied into the nimcache for compilatin. Nim does not copy the header!

Here is some discussion:

* https://github.com/nim-lang/Nim/issues/10971

This is still on a branch because the main code is more flexible, since it can use either the `c` or `cpp` backends.

### Linking with existing **edlib** installation

On the `main` branch, we rely on `pkg-config` to find the **edlib** installation. If those prerequisites are installed, it works great.

### Dynamically loading shard library
The `dynlib` branch shows how to do this.

### Using **nimterop**
See this: https://github.com/sstadick/nimedlib

### Using **nimgen**
See the first commit at: https://github.com/sstadick/nimedlib/commit/f6ed1787582ea29f02ce6e0ce03dee53900c761b
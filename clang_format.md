### **Clang-format hook script**
We use [clang-format](http://clang.llvm.org/docs/ClangFormat.html)-3.8 to automatically format source code according to our [coding conventions](coding_conventions). We highly recommend to automatically reject commits with wrong formatting via a hook script. To setup the hook:
```
cd </path/to/repo/>scripts
./setup-hooks.sh
```

All commits with wrongly formatted source code will be rejected.

***

### **Installing clang-format-3.8**
If your Linux distribution does not ship with clang-format-3.8 you can use the official PPA:

Add the PPA key:

```
wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|sudo apt-key add -

```
Add the repository to `/etc/apt/sources.list` by appending the following line:

```
deb http://llvm.org/apt/trusty/ llvm-toolchain-trusty-3.8 main

```
Update and install clang-format:
```

sudo apt-get update
sudo apt-get install clang-format-3.8
```



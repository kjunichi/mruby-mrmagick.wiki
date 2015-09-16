# How to build with h2o

If you did't get h2o,you must get it.

```
git clone https://github.com/h2o/h2o
cd h2o/deps
```

Then, you get mruby-mrmagick.

```
git clone https://github.com/kjunichi/mruby-mrmagick.git
```

Once we challenge build h2o.

```bash
cd ..
mkdir build
cd build
cmake ..
```

But You get following errors.

```
```

Then,you find *.cxx.o　files.

```

```

You'll get following files.

```
```

then erase .o file which same file name except extention.

```
```

finaly edit CMakeFiles/h2o.dir/link.txt

this part

```
-lm /usr/lib/libz.dylib
```

to

```
-lm -lc++ /usr/lib/libz.dylib
```

this operation means that you add libc++ library to linker program.


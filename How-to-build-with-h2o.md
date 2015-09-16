# How to build with h2o

```
cd deps
git clone 
```

You get following errors.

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


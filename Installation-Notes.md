# To Rectify libqhull.so.5 Import Error

Download and install qhull [here](http://www.qhull.org/download/)

Put the `libqhull.so` file in your `LD_LIBRARY_PATH`.

Make a link to the `.so` file in your `LD_LIBRARY_PATH`.

```
ln -s ~/.local/lib/libqhull.so ~/.local/lib/libqhull.so.5
```

# To Rectify libicui18n.so.48 Import Error
The basic answer is to install the package which creates this, but that requires root, here is the non-root version:

1.  Download source from: http://packages.ubuntu.com/source/precise/icu
    (if you are not on precise, use replace the name, but this will download a different version, this may be rectified by reinstalling apsw in order to recognize the new version, but this is untested)
2.  Unpack it and navigate to ` .../icu/source`
3.  Set the install directory: `$ ./configure --prefix=/path/to/local/installs/`
     (make sure this folder is in your `LD_LIBRARY_PATH` variable)
4.  `$ make`
5.  `$ make install`

That should install the necessary library.


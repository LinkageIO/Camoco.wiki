# To Rectify libqhull.so.5 Import Error

Download and install qhull [here](http://www.qhull.org/download/)

Put the `libqhull.so` file in your `LD_LIBRARY_PATH`.

Make a link to the `.so` file in your `LD_LIBRARY_PATH`.

```
ln -s ~/.local/lib/libqhull.so ~/.local/lib/libqhull.so.5
```

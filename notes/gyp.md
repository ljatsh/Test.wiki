
GYP - generate your projects
============================

History
-------

1. 2018-09-13: initial version

Installation
------------

* download GYP
  ```bash
  git clone https://chromium.googlesource.com/external/gyp.git gyp
  ```
* install on Linux/Mac
  ```bash
  sudo python setup.py install
  ```
* install on Windows(TODO)
  ```bash
  python setup.py install
  ```


Tips
------------

* 'product_prefix': '' can rename product name from libuv.so to uv.so. see [prouct](https://github.com/creationix/gyp/blob/master/test/product/product.gyp)
* 'include' and command options -I both can include other .gypi files. see [differneces](https://gyp.gsrc.io/docs/InputFormatReference.md#Including-Other-Files)


Reference
---------

* > [[GYP|https://gyp.gsrc.io/]]
* > [[GYP Test|https://github.com/creationix/gyp/tree/master/test]]
* > [experimenting with GYP](http://www.rioki.org/2013/02/07/experimenting-with-gyp.html)

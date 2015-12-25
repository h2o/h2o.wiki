## Preparation

* install following packages using `pkg install` command
 * gcc-dev
 * header-math
* install following packages from [OpenCSW](https://www.opencsw.org/)
 * cmake
 * gcc4core
 * see http://www.opencsw.org/manual/for-administrators/getting-started.html for how to install the packages
* install openssl from source
 * libressl failed to build on OpenIndiana 151a8

## Building H2O

```sh
CC='gcc -m64' PKG_CONFIG_PATH=/openssl/install/path/lib/pkgconfig cmake -DCMAKE_INSTALL_PREFIX=/h2o/install/path -DWITH_BUNDLED_SSL=OFF ../..
make h2o
sudo make install
```
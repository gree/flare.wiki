**This document is old, so please read [README.md](https://github.com/gree/flare/blob/master/README.md) or [USAGE.md](https://github.com/gree/flare/blob/master/USAGE.md).**

## From source code

### 1. Installation of Tokyo Cabinet

Flare depends on [[Tokyo Cabinet|http://fallabs.com/tokyocabinet/]]. Installation of Tokyo Cabinet is very simple and see also [[document of Tokyo Cabinet|http://fallabs.com/tokyocabinet/spex-en.html#installation]].

### 2. Installation of Flare

Flare also depends on [[boost|http://www.boost.org/]], so please install boost in advance.

Installation of Flare itself is also simple ("configure -> make -> make install" will do).

    $ git clone https://github.com/gree/flare.git
    $ cd flare
    $ git checkout X.X.X # If you need to specify version.
    $ ./configure --with-boost=/usr/local/boost --with-tokyocabinet=/usr/local/tokyocabinet --prefix=/usr/local/flare
    $ make
    $ sudo make install

(adjust configure options to your installation path)

Some configuration is required before running, so please check [tutorial](Tutorial).

## From Debian package (squeeze)

### 1. Installation of depending packages

please "apt-get install" before installation of additional packages and Flare.

    $ sudo aptitude install zlib1g libbz2-1.0 liblzo2-2 libboost-all-dev

### 2. Installation of additional packages

Download deb files according to your architecture (i386 or amd64), and "dpkg -i".

    $ wget 'http://gree.github.io/flare/files/libzookeeper-mt2_3.3.5+dfsg1-2_amd64.deb'
    $ sudo dpkg -i libzookeeper-mt2_3.3.5+dfsg1-2_amd64.deb
    $ wget 'http://gree.github.io/flare/files/libkyotocabinet16_1.2.76-5+squeeze1_amd64.deb'
    $ sudo dpkg -i libkyotocabinet16_1.2.76-5+squeeze1_amd64.deb
    $ wget 'http://gree.github.io/flare/files/libtokyocabinet9_1.4.48+squeeze3_amd64.deb'
    $ sudo dpkg -i libtokyocabinet9_1.4.48+squeeze3_amd64.deb
    $ wget 'http://gree.github.io/flare/files/libhashkit2_1.0.8-1+squeeze1_amd64.deb'
    $ sudo dpkg -i libhashkit2_1.0.8-1+squeeze1_amd64.deb

All packages are available at https://github.com/gree/flare/tree/gh-pages/files.

### 3. Installation of Flare

It's also simple:

    $ wget 'http://gree.github.io/flare/files/flare_1.1.0-1+squeeze1_amd64.deb'
    $ sudo dpkg -i flare_1.1.0-1+squeeze1_amd64.deb

and please see also [Tutorial](Tutorial).

* Installation [#b92b673b]

#contents

** From source code [#j070e5fd]

*** 1. Installation of Tokyo Cabinet [#x13c4fc6]

Flare depends on [[Tokyo Cabinet>http://tokyocabinet.sourceforge.net/index.html]]. Installation of Tokyo Cabinet is very simple and see also [[document of Tokyo Cabinet>http://tokyocabinet.sourceforge.net/spex-en.html#installation]].

*** 2. Installation of Flare [#i9914fc9]

Flare also depends on [[boost>http://www.boost.org/]], so please install boost in advance.

Installation of Flare itself is also simple ("configure -> make -> make install" will do).

 $ wget 'http://labs.gree.jp/data/source/flare-1.0.5.tgz'
 $ tar zxvf flare-1.0.5.tgz
 $ cd flare-1.0.5
 $ ./configure --with-boost=/usr/local/boost --with-tokyocabinet=/usr/local/tokyocabinet --prefix=/usr/local/flare
 $ make
 $ sudo make install

(adjust configure options to your installation path)

Some configuration is required before running, so please check [[How To>Top/OpenSource/Flare/Document/Tutorial-en]].

** From Debina package [#zb682e5d]

*** 1. Installation of depent packages [#k48e00fa]

please "apt-get install" before installation of Tokyo Cabinet and Flare.

- zlib1g
- libbz2-1.0
- libboost-program-options1.33.1
- libboost-regex1.33.1

like:

 $ sudo aptitude install zlib1g libbz2-1.0 libboost-program-options1.33.1 libboost-regex1.33.1

*** 2. Installation of Tokyo Cabinet [#ha36eea4]

[[Download>Top/OpenSource/Flare/Download-en]] deb files according to your architecture (i386 or amd64), and "dpkg -i".

 $ wget 'http://labs.gree.jp/data/source/tokyocabinet-dev_1.3.20-1_i386.deb'
 $ sudo dpkg -i tokyocabinet-dev_1.3.20-1_i386.deb

*** 3. Installation of Flare [#y8bb55cf]

It's also simple:

 $ wget 'http://labs.gree.jp/data/source/flare_1.0.5-1_i386.deb'
 $ sudo dpkg -i flare_1.0.5-1_i386.deb

and please see also [[How To>Top/OpenSource/Flare/Document/Tutorial-en]].

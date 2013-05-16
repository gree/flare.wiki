* インストール [#pbef7bb7]

#contents

** ソースコードパッケージ [#hdfe3b59]

*** 1. Tokyo Cabinetのインストール [#fe3e64b3]

まずはFlareがストレージエンジンとして利用させていただいている[[Tokyo Cabinet>http://tokyocabinet.sourceforge.net/]]をインストールします。詳細については[[Tokyo Cabinetのドキュメント>http://tokyocabinet.sourceforge.net/spex-ja.html#installation]]を参照してください。

まずは

- [[zlib>http://www.zlib.net/]]
- [[bzip2>http://www.bzip.org/]]

をインストールしておきます(最近のOSでしたらもう既にインストールされていることでしょう)。

次に[[Tokyo Cabinetのページ>http://tokyocabinet.sourceforge.net/]]から最新版のソースコードパッケージをダウンロードします(2008/11/25現在1.3.20が最新版です)。あとは普通にconfigure -> make -> make installです(下記のconfigureオプションは趣味ですので適当に変更してください)。

 $ wget 'http://tokyocabinet.sourceforge.net/tokyocabinet-1.3.20.tar.gz'
 $ tar zxvf tokyocabinet-1.3.20.tar.gz
 $ cd tokyocabinet-1.3.20
 $ ./configure --prefix=/usr/local/tokyocabinet
 $ make
 $ sudo make install

*** 2. Flareのインストール [#o23dc725]

Flareは[[boost>http://www.boost.org/]]を利用しているので、予めこれをインストールしておく必要があります。インストール方法については[[Let's Boostのページ>http://www.kmonos.net/alang/boost/install.html]]がわかりやすいのでこちらをご覧ください。

boostのインストールが完了したらFlareをインストールします。まずは[[ダウンロード>Top/OpenSource/Flare/Download]]から最新版のソースコードパッケージをダウンロードしてください。あとは(繰り返しですが)configure -> make -> make installです(configureオプションについてはご利用の環境に合わせて適宜変更してください)。

 $ wget 'http://labs.gree.jp/data/source/flare-1.0.0.tgz'
 $ tar zxvf flare-1.0.0.tgz
 $ cd flare-1.0.0
 $ ./configure --with-boost=/usr/local/boost --with-tokyocabinet=/usr/local/tokyocabinet --prefix=/usr/local/flare
 $ make
 $ sudo make install

以上でインストールは完了です。起動する前に少しだけ設定が必要なので[[チュートリアル>Top/OpenSource/Flare/Document/Tutorial]]をご覧ください。

** Debianパッケージ [#eaae3aae]

*** 1. 依存パッケージのインストール [#gc893ee4]

Tokyo CabinetとFlareをインストールする前に、以下の依存パッケージをインストールしておきます(以下はetchの場合です)。

- zlib1g
- libbz2-1.0
- libboost-program-options1.33.1
- libboost-regex1.33.1

 $ sudo aptitude install zlib1g libbz2-1.0 libboost-program-options1.33.1 libboost-regex1.33.1

という感じです。

*** 2. Tokyo Cabinetのインストール [#y06af4eb]

[[ダウンロード>Top/OpenSource/Flare/Download]]ページからご利用のアーキテクチャに対応したパッケージ(現在はi386とamd64を提供しています)をダウンロードして、インストールしてください。

以下はi386での例です。

 $ wget 'http://labs.gree.jp/data/source/tokyocabinet-dev_1.3.20-1_i386.deb'
 $ sudo dpkg -i tokyocabinet-dev_1.3.20-1_i386.deb

*** 3. Flareのインストール [#pee2ec23]

こちらも同様です。

 $ wget 'http://labs.gree.jp/data/source/flare_1.0.0-1_i386.deb'
 $ sudo dpkg -i flare_1.0.0-1_i386.deb

インストールが無事完了したら[[チュートリアル>Top/OpenSource/Flare/Document/Tutorial]]をご覧ください。

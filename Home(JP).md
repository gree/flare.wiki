* Flare [#zeab0317]

Flareは[[memcached>http://www.danga.com/memcached/]]互換の分散key-valueストレージサーバです。ただし、memcachedには無い多くの機能がサーバ側に追加されています:

- データ永続性 (persistentなmemcachedとして利用可能です)
- プラガブルストレージ (現在は[[Tokyo Cabinet>http://1978th.net/tokyocabinet/]]のみサポート)
- データレプリケーション (任意の数のスレーブサーバを構築可能です)
- データパーティショニング (masterサーバを任意の数に分割可能です)
- 動的再構築 (slaveサーバやmasterサーバの増設をサービスを停止することなく容易に行うことができます)
- ノード監視 + フェイルオーバー (インデックスサーバにより各サーバを監視し、ダウンした場合にはサービスアウトします。また、masterサーバがダウンした場合はslaveサーバのうち1台がmasterサーバに昇格します)
- リクエストプロキシ (接続されたサーバにデータが存在しない場合はリクエストが適切なサーバへプロキシされるので、どのサーバに接続しても同様のレスポンスが得られます)
- 256バイトを超えるキー、1Mバイトを超えるデータを扱うことができます

現在[[GNU GENERAL PUBLIC LICENSE Version 2>http://www.gnu.org/licenses/gpl-2.0.html]]に基づいてオープンソースソフトウェアとして公開しています。

- [[ダウンロード>Top/OpenSource/Flare/Download]] (latest version: 1.0.17)
- [[ソースコードリポジトリ(github)>http://github.com/gree/flare/tree]]
- [[ドキュメント>Top/OpenSource/Flare/Document]]

** ニュース [#le7767ee]

*** [2013/04/16] 1.0.17.1リリース [#r9593614]

バージョン1.0.17.1をリリースしました。([[detail>http://labs.gree.jp/Top/OpenSource/Flare-en.html#f6749e35]])

*** [2013/02/18] 1.0.17リリース [#uf84edfb]

バージョン1.0.17をリリースしました。([[detail>http://labs.gree.jp/Top/OpenSource/Flare-en.html#cbfd370c]])

*** [2013/01/21] 1.0.16.1リリース [#y58857c6]

バージョン1.0.16.1をリリースしました。([[detail>http://labs.gree.jp/Top/OpenSource/Flare-en.html#bba2b418]])

*** [2012/10/16] 1.0.16リリース [#i29830c1]

バージョン1.0.16をリリースしました。([[detail>http://labs.gree.jp/Top/OpenSource/Flare-en.html#o265fe39]])

*** [2011/03/01] 1.0.12リリース [#r42e5ad6]

バージョン1.0.12をリリースしました。

- バグ修正
-- slave再構築時にデータが欠損する可能性のあるレプリケーションの問題を修正
-- keysコマンドでのエラーハンドリングを修正

*** [2010/11/20] 1.0.11リリース [#f734e9b8]

バージョン1.0.11をリリースしました。

- 機能追加/改善
-- --partition-sizeオプションの追加 (最大パーティション数を指定できます)
-- --partition-modular-virtualオプションの追加 (仮想ノード数を指定できます)

- バグ修正
-- 高負荷時にmasterをreadyからactiveへ移行する際にデッドロックが発生する問題を修正
-- slaveがmasterへ昇格する際に無駄にdumpが行われる問題を修正

→ [[過去のニュース>Top/OpenSource/Flare/News]]

* 互換性 [#f258174e]

#contents
## 非互換部分

### flush_all <expiration time>

memcachedのflush_allコマンドは引数にタイムスタンプを指定することで一定期間後に全データを無効にすることができますが、flareではこの機能はサポートされていません(通常のflush_allコマンドはサポートされています)。

## 上位互換部分

flareはmemcachedに存在しないいくつかのコマンドあるいは文法をサポートしています。

### dump

**syntax**

    dump ([wait]) ([partition]) ([partition size])

**response**

    VALUE [key] [flag] [size] [version] [expiration]
    (data)
    ...
    END

- wait: keyを1つ取得するごとのwait (msec) (default = 0)
- partition: dump対象のpartition
- partition size: dump時のpartitionを計算する場合のpartition数

対象ノードに保持されている全てのデータをdumpします。partition引数が省略された場合には全てのデータをdumpします。

### dump_key (>= 1.1.0)

**syntax**

    dump_key ([partition]) ([partition size])

**response**

    KEY [key]
    ...
    END

- partition: dump対象のpartition
- partition size: dump時のpartitionを計算する場合のpartition数

対象ノードに保持されている全てのキーをdumpします。partition引数が省略された場合には全てのキーをdumpします。

### kill

**syntax**

    kill [thread id]

**response**

    OK

stats threadsコマンドで表示されるスレッドIDで示されるスレッドを終了させます。

### node add (index server only)

**syntax**

    node add [server name] [server port]

**response**

    OK

内部コマンドで、ノードサーバ起動時にインデックスサーバに対して発行されます。

### node role (index server only)

**syntax**

    node role [server name] [server port] [role=(master|slave|proxy)] [balance] ([partition])

**response**

    OK

ノードのrole等を変更します。

### node state (index server only)

**syntax**

    node state [server name] [server port] [state=(active|prepare|down)]

**response**

    OK

ノードのstateを変更します。

### node remove (index server only)

**syntax**

    node remove [server name] [server port]

ノードをインデックスサーバの管理下から外します。stateがdownの場合のみ有効です。

### node sync (index server only)

**syntax**

    node sync
    NODE [server name] [server port] [role] [state] [partition] [balance] [thread type]
    ...

**response**

    OK

内部コマンドで、ノードのroleあるいはstateに変更があった場合にインデックスサーバから各ノードサーバへ発行されます。

### ping

**syntax**

    ping

**response**

    OK

常に"OK"を返します。ノード監視に利用されます。

### stats nodes

**syntax**

    stats nodes

**response**

    STAT [node key]:role [value=(master|slave|proxy)]
    STAT [node_key]:state [value=(active|prepare|down)]
    STAT [node_key]:partition [value]
    STAT [node_key]:balance [value]
    STAT [node_key]:thread_type [value]

ノード一覧を表示します。thread_typeは内部で利用されるスレッドグループのIDです(特に考慮する必要はありません)。

### stats threads

**syntax**

    stats threads

**response**

    STAT [thread id]:type [value]
    STAT [thread id]:peer [value]
    STAT [thread id]:op [value]
    STAT [thread id]:uptime [value]
    STAT [thread id]:state [value]
    STAT [thread id]:info [value]
    STAT [thread id]:queue [value]

スレッド一覧を表示します。thread idは内部で利用されるスレッドIDで、killコマンドで利用します。

### syncオプション

set/add/replace/append/prepend/incr/decrコマンドで利用可能で、

    set key1 0 0 3 sync

のようになります。syncオプションが指定されていると、slaveへのデータの反映が完了したあとでレスポンスを返します(noreplyオプションの逆の動きです)。

### キー長

Flareは250 bytesを超える長さのキーについても扱うことができます。

### データ長

Flareは1Mを超えるデータを扱うことができます(memcachedでは"object too large"となります)。

### proxy識別子

Flareはリクエストをproxyする際に、コマンドの先頭に

     <node key1,node key2,...>

という形で内部的にproxyリストを付加します(主に循環参照防止が目的です)。例えばgetの場合は

     <node3.example.com:12121>get key1

というようになります。


** 非互換部分 [#z4d97fc2]

*** flush_all <expiration time> [#paa2fedc]

memcachedのflush_allコマンドは引数にタイムスタンプを指定することで一定期間後に全データを無効にすることができますが、flareではこの機能はサポートされていません(通常のflush_allコマンドはサポートされています)。

** 上位互換部分 [#sd8ee143]

flareはmemcachedに存在しないいくつかのコマンドあるいは文法をサポートしています。

*** dump [#y2dd4d9f]

:syntax|dump ([wait]) ([partition]) ([partition size])
:response|VALUE [key] [flag] [size] [version] [expiration]~
(data)~
...~
END

- wait: keyを1つ取得するごとのwait (msec) (default = 0)
- partition: dump対象のpartition
- partition size: dump時のpartitionを計算する場合のpartition数

対象ノードに保持されている全てのデータをdumpします。partition引数が省略された場合には全てのデータをdumpします。

*** dump_key (>= 1.1.0) [#f92b515e]

:syntax|dump_key ([partition]) ([partition size])
:response|KEY [key]~
...~
END

- partition: dump対象のpartition
- partition size: dump時のpartitionを計算する場合のpartition数

対象ノードに保持されている全てのキーをdumpします。partition引数が省略された場合には全てのキーをdumpします。

*** kill [#pffd4083]

:syntax|kill [thread id]
:response|OK

stats threadsコマンドで表示されるスレッドIDで示されるスレッドを終了させます。

*** node add (index server only) [#h35903d0]

:syntax|node add [server name] [server port]
:response|OK

内部コマンドで、ノードサーバ起動時にインデックスサーバに対して発行されます。

*** node role (index server only) [#zcff7aff]

:syntax|node role [server name] [server port] [role=(master|slave|proxy)] [balance] ([partition])
:response|OK

ノードのrole等を変更します。

*** node state (index server only) [#ie0a273f]

:syntax|node state [server name] [server port] [state=(active|prepare|down)]
:response|OK

ノードのstateを変更します。

*** node remove (index server only) [#rc8b81b1]

:syntax|node remove [server name] [server port]

ノードをインデックスサーバの管理下から外します。stateがdownの場合のみ有効です。

*** node sync (index server only) [#fe48f301]

:syntax|node sync~
NODE [server name] [server port] [role] [state] [partition] [balance] [thread type]~
...
:response|OK

内部コマンドで、ノードのroleあるいはstateに変更があった場合にインデックスサーバから各ノードサーバへ発行されます。

*** ping [#l623135c]

:syntax|ping
:response|OK

常に"OK"を返します。ノード監視に利用されます。

*** stats nodes [#jea530e6]

:syntax|stats nodes
:response|STAT [node key]:role [value=(master|slave|proxy)]~
STAT [node_key]:state [value=(active|prepare|down)]~
STAT [node_key]:partition [value]~
STAT [node_key]:balance [value]~
STAT [node_key]:thread_type [value]

ノード一覧を表示します。thread_typeは内部で利用されるスレッドグループのIDです(特に考慮する必要はありません)。

*** stats threads [#wc39d557]

:syntax|stats threads
:response|STAT [thread id]:type [value]~
STAT [thread id]:peer [value]~
STAT [thread id]:op [value]~
STAT [thread id]:uptime [value]~
STAT [thread id]:state [value]~
STAT [thread id]:info [value]~
STAT [thread id]:queue [value]

スレッド一覧を表示します。thread idは内部で利用されるスレッドIDで、killコマンドで利用します。

*** syncオプション [#i055a71c]

set/add/replace/append/prepend/incr/decrコマンドで利用可能で、

 set key1 0 0 3 sync

のようになります。syncオプションが指定されていると、slaveへのデータの反映が完了したあとでレスポンスを返します(noreplyオプションの逆の動きです)。

*** キー長 [#s14a42a3]

Flareは250 bytesを超える長さのキーについても扱うことができます。

*** データ長 [#ofea5419]

Flareは1Mを超えるデータを扱うことができます(memcachedでは"object too large"となります)。

*** proxy識別子 [#pc138ff5]

Flareはリクエストをproxyする際に、コマンドの先頭に

 <node key1,node key2,...>

という形で内部的にproxyリストを付加します(主に循環参照防止が目的です)。例えばgetの場合は

 <node3.example.com:12121>get key1

というようになります。

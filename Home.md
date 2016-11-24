# dnsmasq + re

## その位置づけ

元はここからcloneしたもの

 * http://www.thekelleys.org.uk/dnsmasq/doc.html
 * git://thekelleys.org.uk/dnsmasq.git

それの2.77に対して以下を参考にして改造を加えたもの

 * https://github.com/cuckoohello/dnsmasq-regex

## 使い方を簡単に書くところ

### ビルド

#### pcre 
 * pcre をインストール。

```bash
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH
```
PKG_CONFIG_PATH に追加。

#### dnsmasq

makeで普通にコンパイルとかインストールとか。


### 設定

`/:`から`:/` の間にPCREの正規表現が使用できる。

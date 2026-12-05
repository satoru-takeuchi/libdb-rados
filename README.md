## RADOS 上のデータレイアウト

| RADOSオブジェクト | 説明 |
|---|---|
| `<pfx>.dir` | omap: `"/app1/data/x.db"` に 8バイトのファイルID|
| `<pfx>.i.<id>` | xattr `size` にファイル長 |
| `<pfx>.d.<id>.<n>` | `chunk_size` に区切られたデータ |

## 制限

- 使用が強制される設定
  - `DB_PRIVATE`: 環境を使えるのは1プロセスだけ。`
  - `DB_NOMMAP`：付け忘れると内部でmmapが失敗する。
- 使えない設定
  - `DB_MPOOL_AIO`
  - `DB_REGISTER`
  - `DB_SYSTEM_MEM`。
- ディレクトリの renameはできない。

## パッチ適用

```
git clone https://github.com/berkeleydb/libdb.git
cd libdb
git checkout v2026.10.8
git am ../libdb-rados/0001-implement-rados-backend.patch
```


## ビルドとテスト

```sh
cd contrib/rados/
NOSD=2 SIZE=2 STORE=bluestore ./micro-ceph.sh /tmp/ceph # テストに必要なCephクラスタをを作成
export CEPH_CONF=/tmp/ceph/ceph.conf
make # ビルド
./osd-failure-test.sh # テスト
```

`osd-failure-test.sh` はlibdbのデータが複数ディスクに保存されていることを確認するために以下のことをする。

0. 初期状態を表示する。
1. `keyA` を書き込む
2. osd.1 を止める
3. `keyB` を書き込む。デーはosd.0 にだけ書かれる
4. osd.1 を再開する
5. リカバリが終わったことを確認する
6. osd.0 を止める
7. `keyA` と `keyB` を読み出し、値が正しいことを確認する。osd.1 から読むため、ステップ4で `keyB` が osd.1 にコピーされていることが確認できる。

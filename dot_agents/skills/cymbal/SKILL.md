---
name: cymbal
description: コードの定義と呼び出し関係を索引から引く CLI「cymbal」の使い方。関数・クラス・型がどこで定義されているか、関数が何から呼ばれ、何を呼んでいるかを調べるときと、大きいファイルを読む前に中の関数を一覧するときに使う。文字列の検索、ファイル探し、React の部品（JSX）・定数・型の使用箇所を探すときは使わず、rg を使う。
---

# cymbal

`rg` の代わりではなく、補助として使う。cymbal は、見つけられないものをエラーにせず「0 件」と返すことがある。

## 使うとき

git のリポジトリの中で実行する。索引は最初に使ったときに自動で作られ、そのあとも自動で新しくなる。

| 知りたいこと | コマンド |
| --- | --- |
| 関数・クラス・型の定義の場所 | `cymbal search <名前> --no-federate` |
| 定義の中身と呼び出し元をまとめて | `cymbal investigate <名前> --no-federate` |
| 定義の中身だけ | `cymbal show <名前> --no-federate`（同じ名前が多いときは `<ファイル>:<名前>`） |
| ファイルの中の関数・型の一覧 | `cymbal outline <ファイル> -s --no-federate` |
| 関数の呼び出し元 | `cymbal refs <名前> --no-federate` |
| 関数が呼んでいるもの | `cymbal trace <名前> --depth 1 --no-federate` |

- `--no-federate` を必ず付ける。付けないと、同じリポジトリのほかの worktree（別のブランチ）の結果が混ざる
- `cymbal` がなければ `rg` で調べる。勝手に入れない

## `rg` を使うとき

cymbal では見つからないか、抜けるもの。

- 文字列の検索（`cymbal search --text`）とファイルの一覧（`cymbal ls`）: 索引に入る言語のファイルしか見ない。Markdown・JSON・TOML・Dockerfile などが抜ける
- React の部品の使用箇所: `<Button />` は参照に数えられず、`refs` も `impact` も 0 件になる
- 値として渡す関数の使用箇所: `.sort(compare)`、`onClick={handleClick}` など
- 型の使用箇所: `props: Props` など
- 定数: TypeScript と Python の `const LIMIT = 3`・`LIMIT = 3` は、定義も索引に入らない

## 結果を信じる前に

- 0 件や「not found」を「使われていない」「存在しない」と読まない。`rg -n -w <名前>` で確かめる
- 消す、名前を変える、引数を変える前は、件数が出ていても `rg -n -w <名前>` で使用箇所をすべて出す
- 参照は名前だけで照合している。`Get`・`Create` のようなよくある名前では、無関係な呼び出しが混ざる。`impact` の 2 段目より先も同じなので、影響範囲の根拠にしない

v0.19.0 を Go・Python・TypeScript（TSX）で試して書いた。ほかの言語では、抜けるものが違うかもしれない。

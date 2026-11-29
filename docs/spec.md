# 外部仕様

rev-callgraph は指定した関数・メソッドへ到達する呼び出し元を逆向きにたどります。target は関数が `<package>.<FuncName>`、メソッドが `<package>.<TypeName>#<MethodName>` です。対象 symbol の定義が現在の source に無くても、呼び出し元を示せる場合はその target を起点にします。

## バージョン表示

`rev-callgraph --version` はターゲットなしで実行でき、バージョンを標準出力へ一行表示して終了コード `0` で終了します。
解析は実行しません。

表示する値はビルド時に指定したリリースバージョン、`vcs.revision`、有効な `BuildInfo.Main.Version`、`unknown` の順に選びます。
`(devel)` はモジュールバージョンの候補から除外します。
コミットハッシュは表示時に先頭 12 桁へ短縮し、`vcs.modified=true` の場合は `-dirty` を付けます。

| ビルド情報 | 表示例 |
| --- | --- |
| リリースバージョンとコミットあり | `v1.2.3 (abcdef012345)` |
| リリースバージョンとコミットあり、作業ツリーに変更あり | `v1.2.3 (abcdef012345-dirty)` |
| コミットあり | `abcdef012345` |
| コミットあり、作業ツリーに変更あり | `abcdef012345-dirty` |
| リリースバージョンあり、コミットなし | `v1.2.3 (revision: unknown)` |
| 有効なモジュールバージョンのみ | `v1.2.3` |
| 表示できる情報なし | `unknown` |

### ビルド時のバージョン指定

通常の `go build` は Go 標準の VCS 情報埋め込みを使います。
`go run` でコミット情報を表示するには `-buildvcs=true` を指定します。
リリースバージョンは `go build` と `go run` のどちらでも `-ldflags -X` で指定できます。

```bash
go run -buildvcs=true -ldflags='-X github.com/meian/rev-callgraph/cmd.releaseVersion=v1.2.3' . --version
```

リリース用バイナリは Git の checkout で、リポジトリのルートからビルドします。

```bash
go build -buildvcs=true -trimpath -ldflags='-X github.com/meian/rev-callgraph/cmd.releaseVersion=v1.2.3' .
go version -m -json ./rev-callgraph
```

リリース CI は前処理の後に `git status --porcelain --untracked-files=all` の出力が空であることを確認してからビルドします。
ビルド後は `go version -m -json` の結果から `vcs=git`、`vcs.revision` と対象コミットの一致、`vcs.modified=false` を必須とします。

[`Release` workflow](../.github/workflows/release.yml) は `v1.2.3` のような `v<数字>.<数字>.<数字>` 形式のタグを新規 push すると起動し、タグ名をリリースバージョンとして埋め込みます。
公開直前にリモートタグが指すコミットとビルド対象のコミットを照合し、一致した場合に 5 環境向けの配布物と `SHA256SUMS` を添付して GitHub Release を公開します。
同じタグで再実行しても、公開済みの Release があれば作成は失敗し、既存の添付ファイルを保持します。
配布物を修正するときは新しいバージョンのタグを使います。

`--version` と `go version -m` は、バイナリに記録されたビルド情報を示します。
配布物の同一性は、ダウンロードしたバイナリまたはアーカイブそのものの SHA-256 を GitHub Release の掲載値と照合して確認します。

## 解析対象

`--dir` 以下の `go.mod` を再帰的に発見し、各 module 内で source を探索します。
nested module の directory では親の探索を止め、その内側は nested module 自身の探索で扱います。
各 source は最も内側の module に所属し、`vendor` と `.git` は走査しません。
現段階では全 module の対象 source を収集し、依存関係による読み込みの絞り込みは行いません。

module 系列は、module path の `/v2` 以降の suffix または `gopkg.in` の `.vN` を優先します。それがなければ、ワークスペース内の `require` version の major から一意に推定します。local `replace` で指された module もその対象です。発見済みの置換先は import の解決にも反映します。version 限定の `replace` は選択中の `require` version に一致するときだけ適用し、全 version 向けの指定より優先します。置換先 version が指定されている場合は、その major を系列判定に用います。同じ major なら minor・patch 差は許容します。`v0` と `v1` は異なる系列です。参照が無い場合や `v0` と `v1` の要求が混在する場合など、系列を一意に決められない module は不明として扱い、系列が必要な module 間接続を推測しません。系列は API 互換性の保証ではありません。

symbol set は `runtime`（既定）と `test` です。`runtime` は `*_test.go` を除外します。`test` はそれらと `package foo_test` の external test package を含めます。対象 GOOS/GOARCH を指定すると、その環境に合う filename suffix と `//go:build` 条件の source を選びます。未指定の軸には実行環境の値を使います。cgo と custom build tags は内部の build context で扱いますが、初期 CLI に専用フラグはありません。対象 GOOS/GOARCH が実行環境と異なる場合、cgo は既定で無効です。

通常ファイルと同じ宣言名の internal test は同じ package に属し、異なる宣言名の external test は別の解析用 identity を持ちます。
外部テストの関数・型はその package 内の同一・別ファイルから参照でき、通常 import の共有定義候補には含めません。
外部テストから通常 package への明示 import は維持します。
定義・型比較・caller cache・逆探索・循環判定は package identity を含めて扱い、同じ公開 ID による上書きや経路の混合を防ぎます。

公開ターゲットに複数の定義が対応する場合は、CLI/API とも `ambiguous target` と候補所在地を含むエラーを返します。
定義のないターゲットの検索は維持し、曖昧でない既存の入力形式は変えません。
所在地によるターゲットの追加指定構文はありません。

## 解決と互換性

各 call edge は別々の `resolution` と `compatibility` を持ちます。

| 項目 | 値 | 意味 |
| --- | --- | --- |
| resolution | `resolved` | ワークスペース内で定義が見つかり、探索可能 |
| resolution | `external` | 宣言を把握できるが、探索対象外の境界 |
| resolution | `unknown` | 必要な探索後も定義情報が不足 |
| compatibility | `compatible` | 現在の定義に対して確認した範囲で成立 |
| compatibility | `incompatible` | 現在の定義との明確な不一致を検出 |
| compatibility | `unknown` | 型や宣言などの情報不足で判定不能 |

解析中の「未ロード」は `unknown` と区別します。欠落した symbol、引数数や既知の型、variadic、結果数や既知の結果型などを検査し、非互換の理由を `issues` に保持します。型情報が不足する場合は無理に非互換と判定せず `unknown` とします。定数の表現可能範囲、判明している配列長、値型・ポインタ型および埋め込みによる method set も検査します。別ファイルの定義を参照する関数値呼び出しとメソッド式も、定義を追加探索して解決します。制御文や各節で宣言した変数はその有効範囲に限って名前を隠し、文の外側の import・symbol 解決へ持ち越しません。配列長などの型情報を確定できない場合は `unknown` とします。完全な Go type checker による build 成否判定ではありません。reflection や動的な関数値の全候補列挙、複雑な generic constraint の証明は行わず、情報が不足する判定は `unknown` にします。

cgo は `import "C"` に対応し、preamble や source と同じディレクトリにある直接 include された header の単純な C 宣言から名前と引数型を読める範囲で `external` と互換性を判定します。複雑な macro、C の全構文や header の依存連鎖を網羅するものではなく、情報を取得できなければ `unknown` です。標準ライブラリも指定した build context で関数・receiver 付きメソッドの宣言を探し、参照できた場合は `external` として終端にします。外部宣言を解析できない場合は `unknown` / `definition-unavailable` として探索を継続し、同一実行内で失敗した宣言を繰り返し解析しません。同名の関数と別の型のメソッドを区別し、メソッド式では式に書かれた receiver 型を第一引数の型として扱い、その型の method set に対象メソッドが含まれるかを別途検査します。値 receiver のメソッドは `T.M` と `(*T).M` の双方で利用できますが、ポインタ receiver のみのメソッドを `T.M` として利用する式は非互換です。

通常のメソッド呼び出しでは、receiver 型の method set と式のアドレス可能性を検査します。
`func (*T) M()` のみがある場合、`T{}.M()`、`T` を返す関数の `makeT().M()`、`map[K]T` の `m[k].M()` は非互換です。
アドレス可能な変数の `t.M()`、slice 要素の `s[i].M()`、ポインタの `(&T{}).M()` は互換です。
埋め込みポインタ経由で値型の method set に含まれるメソッドも利用できます。
埋め込まれた型エイリアスやその連鎖は、参照先の型と同じ埋め込み深さで扱います。
解決できた関係は非互換でも残し、理由を `receiver-addressability` として記録します。
判定に必要な式のアドレス可能性や method set の情報が不足する場合は `unknown` とします。

逆探索は `compatible` と `unknown` の辺では継続します。`incompatible` の caller 自身は結果へ残し、その caller より上位では停止します。`external` は終端です。同一 caller から同一 callee への呼び出しでも、解決・互換性・非互換理由が異なる場合は別の辺・木の枝として残します。そのため一部の call site が非互換でも、別の互換な call site を通る上位探索は継続します。判定が同じ呼び出しは表示をまとめます。cycle は表示して再帰を止めます。`--max-depth` が正の値なら起点を深さ 0 として探索を制限し、`0` 以下なら深さ制限はありません。

import に明示された alias を優先し、省略時はワークスペースで収集した package 宣言名、または対象 build context で取得した標準ライブラリの package 宣言名を使います。例えば `math/rand/v2` は `rand` として認識します。
`foo/` が `package bar`、`bar/` が `package foo` でも、各 import path を基準に対応付けます。
宣言名から親・兄弟ディレクトリを検索しません。宣言名を取得できない場合は import path の末尾を使います。

channel 型は送信専用・受信専用・双方向を区別します。双方向から片方向への代入は型名と要素型の条件を満たす場合に許容し、方向が異なる片方向同士や片方向から双方向への代入は非互換です。

標準ライブラリ型への type alias を経由するメソッド呼び出しは、aliasの連鎖とポインタを辿って元の型の宣言へ解決し、`external` の終端として扱います。aliasではない独立した定義型に、元の型のメソッドを引き継がせることはありません。

### 既知の判定制限

- `nil` リテラルの引数は型情報を保持できず `unknown` になる場合があります。名前付き型・interfaceを含む代入判定と併せて対応予定です（[#63](https://github.com/meian/rev-callgraph/issues/63)）。
- 別ファイルで宣言されたchannel型からの受信値は、要素型を確定できず `unknown` になる場合があります。受信元の型定義を遅延取得する改善で追跡します（[#64](https://github.com/meian/rev-callgraph/issues/64)）。どちらも `unknown` の辺からの探索は継続します。
- 埋め込み要素を持つ interface への代入互換性は、適合を確定できる場合でも `unknown` になることがあります。`unknown` の辺からの探索は継続します（[#61](https://github.com/meian/rev-callgraph/issues/61)）。

## 出力

同じ結果内に同じ公開 ID の別シンボルが現れた場合、名前に `[/absolute/package/directory; package]` または `[/absolute/package/directory; external-test]` を付記します。
全形式で同じ区別を使い、JSON の nodes や DOT の頂点を誤って統合しません。
結果内で衝突しない ID と既存 JSON 構造は維持します。
引数型・戻り値型の診断で同じ公開型名が異なる package identity を指す場合も、型名に所在地と package 種別を付記します。
内部 identity の符号化文字列は出力しません。

`--format tree`（既定）は起点と呼び出し元の木を 2 スペースずつ字下げします。main と cycle にはそれぞれ `[main]`、`(cycled)` を付けます。通常の `resolved` / `compatible` 辺以外には `[resolution=..., compatibility=...]` と issue の kind を付けます。

`--format json` の既定 `nested` は次の形です。

```json
{"name":"example.com/app.Target","callers":[{"name":"example.com/app.Caller"}]}
```

`--json-style edges` は `root`、辞書順の `nodes`、`caller`・`callee` の `edges` を持ちます。通常の `resolved` / `compatible` 辺では `resolution` と `compatibility` を省略し、欠けている値はこの組み合わせを意味します。その他の辺では、両者を独立した object として出力し、`compatibility.issues` に構造化した理由を載せます。`nested` ではこの metadata を該当 caller node に載せます。`main` と `cycled` は true の場合にのみ載せます。

`--format dot` は `digraph rev_callgraph` を出力し、辺は `caller -> callee` です。通常の辺以外は `resolution / compatibility` の label を付けます。

出力形式を変える場合は、実装・テスト・[使い方](usage.md)・この仕様・[AI 向け設計](ai/architecture.md) を同じ変更内で同期します。

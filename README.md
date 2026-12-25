# MakeAssignReceipt | GNU Make 変数設定の引継ぎ監査

[配布ZIPをダウンロード](./MakeAssignReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**同じ変数・同じ設定値に見えても、= と := の変更や環境変数によって別の定義が使われる。** GNU Make 4.4.1 の限定した変数割当契約を、複数の明示シナリオで旧新比較する無料オフライン CLI です。実 Makefile やシェル、実コンパイル、現在の環境変数を読み込まず、明示 JSON の CFG_ 変数だけをモデル化します。

値だけでなく origin / flavor / raw、割当の寄与ID、参照を取り込んだ時点、無視された理由を分けて報告。候補に指定した = / := の変更だけで選択済みの旧設定を再現できるか、最大6反転候補の全組合せを調査します。

## 試す

ZIP を全展開し MakeAssignReceipt フォルダで実行。Python 3.10 以降の標準ライブラリのみ（3.12.16、3.13.5で確認）。

~~~sh
python make_assign_receipt.py examples/immediate_to_recursive/contract.json
python make_assign_receipt.py examples/same_value_binding/contract.json > report.json
python make_assign_receipt.py examples/conflicting_policies/contract.json --fail-on-hold
~~~

Windows は py -3、macOS/Linux は python3 でも可。正常報告は終了コード0、不正入力は2。--fail-on-hold 指定時は計画保留なら報告出力後に3。入力を書き換えません。

### 例

- immediate_to_recursive: CFG_A を alpha と置き、旧 CFG_B := $(CFG_A) はその時点の alpha を保持。後で CFG_A を omega に変更。新 CFG_B = $(CFG_A) は遅延で omega。指定した capture 行を := へ戻す反転1回で維持可能。
- same_value_binding / same_value_policy: 現時点で同じ値でも flavor/raw が異なる。binding 維持なら反転が必要、value 維持だけなら不要。
- empty_environment: 明示的な空の環境変数を ?= では上書きしないが、普通の = では上書きする。
- environment_origin_promotion: -e 付きで環境値が勝つことは同じでも、?= のスキップと = の優先順位競合で origin が異なる。
- override_commandline / override_conditional: コマンドラインや条件付き割当の優先順位。
- ignored_immediate_cycle: コマンドラインにより採用されない := でも右辺の循環が先に評価され、実 make が失敗する。= に戻すことで選択した設定だけの評価を回復する。
- conflicting_policies: それぞれ単独では維持可能でも、同じ変数の即時/遅延選択が競合して両立しない。
- six_alternatives / equal_minimum / unselected_collateral: 全64変種探索、同点、選択外変数への副作用。
- ほか空 +=、未定義と空、循環、寄与元変化、比較のみの例。

全19例に contract.json と実CLI report.json を収録しています。

## 入力

UTF-8 JSON（BOMなし）。version=1。before / after は宣言された順序の割当列。id は行の安定識別子、name は CFG_ で始まる限定ASCII変数名、op は = / := / += / ?=、override は真偽値、value は限定ASCIIの文字列と $(CFG_NAME) 参照。先頭にリテラル空白は置けません。後ろ・途中の空白は保持。env / cli はシナリオの明示辞書、値はリテラルのみ。env_wins は make -e 相当。実環境やユーザーの Makefile を渡す必要はありません。

~~~json
{
  "version": 1,
  "before": [
    {"id":"first","name":"CFG_A","op":"=","override":false,"value":"alpha"},
    {"id":"capture","name":"CFG_B","op":":=","override":false,"value":"$(CFG_A)"},
    {"id":"late","name":"CFG_A","op":"=","override":false,"value":"omega"}
  ],
  "after": [
    {"id":"first","name":"CFG_A","op":"=","override":false,"value":"alpha"},
    {"id":"capture","name":"CFG_B","op":"=","override":false,"value":"$(CFG_A)"},
    {"id":"late","name":"CFG_A","op":"=","override":false,"value":"omega"}
  ],
  "scenarios": [{"id":"default","env":{},"cli":{},"env_wins":false}],
  "queries": [{"name":"CFG_B","preserve":"binding"}],
  "alternatives": ["capture"]
}
~~~

queries の preserve:
- value: 各シナリオの旧展開値の維持（未定義と定義済み空は同じ値）
- binding: 旧展開値・origin・flavor・raw の維持
- none: 比較のみ（計画制約には含めない）

alternatives は新版の = または := の行IDのみ、6件まで。変更可能な箇所を指定し、勝手に他の行や優先順位を変えることはありません。実際の設定名を明示モデルへ置換する際は、他のスコープ・特殊変数・関数に依存していないか確認してください。機密値や実資格情報は入れないでください。

## 報告の読み方

各 scenarios に before/after の events と queries。events は割当直前直後の raw、origin、flavor、contributors、applied/conditional_defined/empty_append_noop/ignored_priority/ignored_environment_override などの理由。GNU Make では「無視」される代入でも、:= や既存simpleへの += の右辺が即時評価されることがあります。parse_cycle と query の cycle を区別。limit/parse_limit はモデルの上限による保留であり、実 make が失敗するという意味ではありません。

queries は raw（未展開の定義又は即時展開後の値）、value、origin、flavor、寄与した行ID、異なる依存元の集合。captured_at は即時評価で参照した行ID、null は最終時点で遅延解決した元。複数回参照は集合として記録します。changes は値・結合（raw/origin/flavor）・寄与証跡の変化、同値なのに異なる結合／寄与元を区別します。provenance は診断用で binding 維持制約には含みません。

plan は列挙したシナリオ全て、選択した制約全ての同時成立を検査。alternatives の 2^n 全変種を比較し、変更行数が最少、同点なら変更ID列の辞書順で一つ選択し同点数も報告。ready の candidate_assignments は候補 JSON、proposed_scenarios に全照会（選択外も含む）と差分。実環境に適用しません。held_baseline は選択旧照会が未評価、held_no_common_variant は有限シナリオ内の全変種に共通解なし、held_search_limit はモデル上限を超えた変種があり最小性を確定できない場合。後二者や旧保留では修復案を出しません。individual_feasible_variants は単独条件の成立数、not_requested は比較のみ。

## 範囲

GNU Make 4.4.1、単一グローバルスコープ、CFG_ 大文字ASCII識別子、単純リテラルと $(CFG_NAME) 参照、上記4演算子のみ。ファイル160行ずつ、シナリオ12、照会40、反転候補6、値入力500文字、拡張値32,768文字、依存集合3,000、参照スタック40、入力1 MB。重複ID/JSONキーや未知項目、不正構文を拒否。

ターゲット固有・パターン固有変数、include、条件ディレクティブ、define/undefine、export/unexport/private、組込み変数、自動変数、関数、eval、shell、:= 以外の即時構文、間接参照、置換参照、レシピ、MAKEFLAGS、再帰make、外部コンパイル、実環境の依存関係は対象外。makeの完全な解析・実行器や安全保証ではありません。シナリオは有限で、実運用では信頼できる設定で独立したビルド確認を行ってください。ツールは make を実行しません（配布テストは自作の無害な合成割当のみを実 make で検証します）。

English（配布ZIP内: `README.en.md`） | 検証・既存差分（配布ZIP内: `VERIFICATION.md`） | [MIT](LICENSE)

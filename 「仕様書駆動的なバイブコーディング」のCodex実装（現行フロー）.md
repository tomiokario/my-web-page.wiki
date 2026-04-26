本記事では「[仕様書駆動的なバイブコーディング - TOMIOKARIO](https://scrapbox.io/tomiokario/%E4%BB%95%E6%A7%98%E6%9B%B8%E9%A7%86%E5%8B%95%E7%9A%84%E3%81%AA%E3%83%90%E3%82%A4%E3%83%96%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)」をCodexのマルチエージェント運用に落とし込む現行フローを記述する。

旧記事は [[「仕様書駆動的なバイブコーディング」のCodex実装]] として残し、本記事では現在の運用で追加された validation profile、reference extraction、evidence handoff、intent review の扱いを中心に整理する。

## 1. 概要

このやり方では、全体を次の 4 つのブロックで考える。

1. Issue作成と仕様合意
2. validation profile と reference extraction
3. 実装と fresh review
4. intent review と Human-on-the-loop の最終判断

以前の整理では、Issue作成、fresh review、intent review の 3 ブロックを中心に考えていた。
現行フローでは、実装前に「何を evidence として確認するか」を明示するため、validation profile と reference extraction を独立した関心として扱う。

ここで重要なのは、review の役割を混ぜない点である。

- 質問AIは、不足仕様と確認条件を人間に聞く前の形へ整理する
- 実装AIは、合意済み仕様と validation profile に沿って実装し、evidence handoff を返す
- fresh review は、Issue・関連コメント・差分・evidence を見る
- intent review は、人間との会話で得た一次情報を見る

fresh review は技術的な整合確認であり、intent review は趣旨適合確認である。
この 2 つを分けることで、「コードとしては合っているが、人間が重視していた点から外れている」という失敗を拾いやすくする。

## 2. 全体像

```mermaid
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant Q as 質問AI
    participant I as 実装AI
    participant F as fresh reviewer
    participant T as intent reviewer

    rect rgb(245,245,255)
        Note over H,O: 1. Issue作成と仕様合意
        H->>O: ラフな要望
        loop 仕様が固まるまで
            O->>Q: 要望・制約・参照元
            Q-->>O: 質問案・変更タイプ・完了条件
            O->>H: 質問
            H-->>O: 回答
        end
        O->>H: Issue案
        H-->>O: 合意
    end

    rect rgb(245,255,255)
        Note over O,Q: 2. validation profile と reference extraction
        O->>Q: 合意済み仕様の整理
        Q-->>O: 変更タイプ・必要 evidence・参照元から採用する特徴
        O->>I: acceptance criteria と validation profile
    end

    rect rgb(245,255,245)
        Note over O,I: 3. 実装と fresh review
        loop fresh review が OK になるまで
            I->>I: 実装・テスト・ドキュメント更新
            I-->>O: 差分・検証結果・evidence handoff
            O->>F: Issue・関連コメント・差分・evidence
            F-->>O: findings または OK
            O->>I: 必要な修正依頼
        end
    end

    rect rgb(255,245,245)
        Note over O,H: 4. intent review と最終判断
        O->>T: 一次情報 handoff・差分・validation profile
        T-->>O: 趣旨適合確認
        O->>H: 変更内容・確認結果・残課題
        H-->>O: OK または 修正依頼
    end
```

## 3. Issue作成

### 3.1 位置づけ

Issue作成は Human-in-the-loop で進める。

この段階では、人間がやりたいことを説明し、質問に答え、Issue の内容に合意する。
質問AIは、人間へ直接質問せず、親オーケストレータへ質問案と論点整理を返す。

### 3.2 質問AIが整理するもの

質問AIは、少なくとも次を整理する。

- 目的
- 変更タイプ
- acceptance criteria
- validation profile
- reference extraction
- 今回やること
- 今回やらないこと
- 人間に聞くべき質問

変更タイプは、たとえば次のように分類する。

- `ui-design`: UI、レイアウト、テーマ、CSS、コンポーネント見た目の変更
- `script-cli`: CLI、変換スクリプト、import/export、バッチ処理
- `data-publication`: 出版物データ、正本 JSON、生成物 JSON、researchmap 連携
- `content-markdown`: Markdown コンテンツ、画像、リンク、多言語本文
- `docs-process`: 運用ルール、README、手順書、agent 定義
- `test-only`: テスト追加やテスト整理のみ
- `infra-config`: build、deploy、CI、設定ファイル

ここで変更タイプを決めておくと、以降の実装と review で必要な evidence が揃えやすくなる。

## 4. validation profile と reference extraction

### 4.1 validation profile

validation profile は、「この種類の変更なら何を evidence として確認するか」を定義するものである。

たとえば、変更タイプごとに次のような evidence を求める。

- `ui-design`: 参照 HTML/CSS、DesignSystem、既存 UI から採用する構造、token、状態、配置基準。global CSS、theme token、hover / active / underline / focus、responsive への影響。
- `script-cli`: CLI 入出力、fixture、dry-run、エラーケース、既存データを保持する確認。
- `data-publication`: `publication_master.json` と生成物の整合、変換コマンド、schema、タイトル重複、import/export 手順の整合。
- `content-markdown`: リンク切れ、画像参照、言語別導線、日本語 / 英語の更新漏れ。
- `docs-process`: `AGENTS.md`、README、関連手順書、`.codex/agents/*.toml` の整合。

validation profile は、確認作業を増やすためではなく、変更内容に合った確認へ絞るために使う。

### 4.2 reference extraction

UI / design 変更で temp HTML/CSS、DesignSystem、既存 UI などの参照元がある場合は、実装前に reference extraction を行う。

reference extraction では、参照元から採用すべき特徴を構造化する。

- レイアウトの構造
- 余白
- カード化の有無
- 色 token
- hover / active / focus の状態
- underline や link color の扱い
- 位置指定の基準
- responsive の振る舞い

たとえば「左下」と言われた場合は、viewport の左下なのか、footer の左下なのか、親 container の左下なのかを acceptance criteria に落とす。
この段階で位置や状態の基準を言語化しておくと、実装後に「見た目が違う」という補正が起きたときも、どの条件が抜けていたかを追いやすくなる。

## 5. 実装と evidence handoff

### 5.1 実装AIの役割

実装AIは、合意済み Issue と validation profile に沿って実装する。

実装AIが持つ情報は、次に絞る。

- 合意済み仕様
- acceptance criteria
- validation profile
- reference extraction
- 対象ファイル
- 必要なテストや確認手順
- 既知の findings

親オーケストレータは、実装AIの起動後にコードレベルの詳細を抱え込まない。
実装都合の理解が必要になった場合は、実装AIから最小限の handoff を受け取る。

### 5.2 evidence handoff

実装後、実装AIは evidence handoff を返す。

evidence handoff には、次を含める。

- 何を変更したか
- どの validation profile を満たしたか
- 参照元の特徴をどこに反映したか
- 実行したテストや確認
- 残っているリスク

UI / design 変更であれば、reference extraction の各項目がどの selector、component、theme token で満たされたかを示す。
script / CLI 変更であれば、入力、出力、fixture、dry-run、エラーケースのどれで確認したかを示す。

## 6. fresh review

### 6.1 位置づけ

fresh review は Human-out-of-the-loop の実装ループの中で回す。

fresh reviewer が見るのは二次情報である。

- Issue 本文
- 関連コメント
- 現在の差分
- validation profile
- reference extraction
- evidence handoff

fresh reviewer は、以前の長い会話文脈を引き継がない。
これにより、要求とのズレ、回帰、検証不足を fresh な目で見やすくする。

### 6.2 fail-closed

validation profile が必要な種類の変更なのに profile が未定義の場合、fresh review は OK を返さない。
profile に対する evidence が欠けている場合も、OK を返さない。

これは review を厳しくするためではなく、確認すべき観点が空のまま通ってしまうことを防ぐためである。

## 7. intent review

### 7.1 位置づけ

intent review は Human-on-the-loop の前に行う趣旨適合確認である。

intent review が見るのは二次情報ではなく、一次情報である。

- 人間との対話で何が言われたか
- 人間が本当に重視していたことは何か
- Issue に十分には落ちていない優先順位は何か
- 途中で追加された補正指示は何か

### 7.2 補正指示の扱い

実装中に人間から補正指示が入った場合、その補正は acceptance criteria に昇格する。

たとえば、UI の位置、文字色、link color、hover の色、underline の見え方などが途中で補正された場合、intent review はそれらが validation profile と現在差分に反映されているかを見る。

ここで重要なのは、補正を単なる会話の履歴として流さないことである。
人間が明示した補正は、次の review で確認できる条件へ変換する。

## 8. 親オーケストレータの state

親オーケストレータが常時持つ情報は、次の最小集合に絞る。

- 対象 Issue / PR と今回の目的
- 合意済み仕様と acceptance criteria
- 変更タイプ
- validation profile
- reference extraction
- 最新の review 結果
- 一次情報 handoff の参照先
- 次に依頼する role

実装都合の詳細な reasoning や、コードの読み解きメモそのものは常時保持しない。
これにより、親オーケストレータが実装担当の役割を抱え込み、role が混線することを防ぐ。

## 9. 運用ルールの書き方

運用ルールや手順書を更新するときは、求められていない確認手段や作業を先に持ち出して否定する書き方を避ける。

原則として、「何をしないか」よりも「何を入力・判断・evidence とするか」を書く。
既存の過剰ルールを明示的に緩和する場合だけ、否定形の記述を使う。

この書き方にすると、変更タイプごとの確認が過不足なく定義されやすい。
UI 変更では UI に必要な evidence を、script 変更では script に必要な evidence を、それぞれ選びやすくなる。

## 10. 完了報告

完了報告では、次を共有する。

- 何を変更したか
- どの確認を行ったか
- fresh review を実施したか
- intent review を実施したか
- 未実施の確認がある場合、その理由と残っているブロッカー

人間向けの PR / Issue コメントでは、内部の role 名や進行用語をそのまま出さず、読み手が分かる言葉で「何を直したか」「何を確認したか」「何が残っているか」を書く。

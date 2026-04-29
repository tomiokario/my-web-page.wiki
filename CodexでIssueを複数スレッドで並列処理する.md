# CodexでIssueを複数スレッドで並列処理する

本記事では、Codex で複数の Issue を同時に進める運用を大まかに整理する。repo では、この運用を呼び出すための `$parallel-issue-processing` skill を用意している。

複数の Issue を複数のスレッドと `git worktree` で分け、同時に進めるケースを扱う。1 つの Issue の中で複数の AI に役割分担させる話と区別し、複数の Issue をそれぞれ独立した作業単位として走らせる。

全体の方針と流れを説明する。細かいコマンド、validation profile、agent の入出力契約は、本体リポジトリ側の運用定義や手順書を見る。

## 1. ねらい

この運用のねらいは、互いに独立して進められる Issue を同時に処理しつつ、差分の混線や merge 後の後片付け漏れを防ぐことである。

そのために、作業を次の 5 つに分ける。

1. Issue 一覧を見て、close してよいものを除く
2. 残った Issue の依存関係を整理する
3. 並列に進められる単位を決める
4. Issue ごとに worktree、作業ブランチ、Codex スレッドを分ける
5. Pull Request の状態を集約し、merge 後の worktree とブランチを片付ける

ポイントは、実装を並列化しても、実行順序、Pull Request の状態、merge 後の後片付けを進行管理スレッドに集約することにある。

## 2. 全体像

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "actorBkg": "#2f3a46", "actorBorder": "#9fb3c8", "actorTextColor": "#f5f7fa", "lineColor": "#c8d2dc", "signalColor": "#c8d2dc", "signalTextColor": "#f5f7fa", "noteBkgColor": "#3a342c", "noteTextColor": "#fff7ed", "loopTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
sequenceDiagram
    participant H as 人間
    participant C as 進行管理スレッド
    participant A as Issue A スレッド
    participant B as Issue B スレッド
    participant G as GitHub

    H->>C: 複数 Issue の対応依頼
    C->>G: Issue 一覧を取得
    G-->>C: open Issue
    C->>C: close 候補と依存関係を整理
    C->>H: 実行順序と並列グループを共有

    par Issue A
        C->>A: worktree と handoff
        A->>A: 実装・検証・レビュー
        A->>G: Pull Request 作成
    and Issue B
        C->>B: worktree と handoff
        B->>B: 実装・検証・レビュー
        B->>G: Pull Request 作成
    end

    C->>G: Pull Request とチェック状態を確認
    H-->>C: merge 完了を連絡
    C->>C: worktree とブランチを後片付け
```

## 3. Issue の棚卸し

最初に、進行管理スレッドが open Issue を一覧化する。

Issue の棚卸しでは、close してよいもの、仕様確認が必要なもの、実装できるもの、他の Issue の完了を待つものを分ける。

close してよい Issue がある場合は、なぜ完了扱いでよいかを短く整理し、Issue にコメントする。実際に Issue を close するのは人間が行う。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "lineColor": "#c8d2dc", "nodeTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
flowchart LR
    A["open Issue"]
    B["close 候補"]
    C["仕様確認"]
    D["並列実行候補"]
    E["順番待ち"]

    A --> B
    A --> C
    A --> D
    A --> E

    classDef main fill:#2f3a46,stroke:#9fb3c8,color:#f5f7fa;
    classDef point fill:#3a342c,stroke:#d6b17a,color:#fff7ed;
    classDef work fill:#2b4038,stroke:#9cc7b0,color:#f2fbf7;
    class A main;
    class B,C point;
    class D,E work;
```

## 4. 並列化の判断

並列に進めてよい Issue は、変更対象や判断材料が十分に分かれているものに限る。

たとえば、ドキュメントだけを触る Issue と、テスト設定だけを触る Issue は並列化しやすい。一方で、同じデータモデル、同じ Markdown 読み込み処理、同じ出版物生成物を触る Issue は、先に順序を決めた方がよい。

進行管理スレッドは、各 Issue について次を確認する。

- 変更対象ファイルが重なっているか
- 片方の完了で、もう片方の仕様判断が変わるか
- 同じテストや生成物を触るか
- 先に merge されたとき、後続 Pull Request の rebase が重くなるか
- 人間確認や外部サービス確認が必要か

独立性が高いものは同じ並列グループへ入れる。衝突しやすいものは順番を固定する。

## 5. worktree とスレッドの分離

並列実行では、1 つの Issue につき 1 つの worktree、1 つの作業ブランチ、1 つの Codex スレッドを用意する。

```text
my-web-page/
  tmp/
    worktrees/
      issue89/
      issue90/
      issue91/
```

この形にすると、各スレッドは自分の worktree だけを見て作業できる。差分、テスト、commit、Pull Request も Issue ごとに分かれ、作業の混線が起きにくい。

`tmp/` は gitignore 済みなので、親 worktree の差分に混ざりにくい。Codex の writable root が本体リポジトリだけでも、各作業スレッドが自分の worktree を編集でき、進行管理スレッドが merge 後に削除できる。

ただし、`git worktree remove` は `.git/worktrees/` も更新する。sandbox 設定によっては通常実行で削除が止まるため、その場合は `git worktree remove` の承認を取って後片付けする。

## 6. 進行管理スレッドの役割

進行管理スレッドは、実装の細部を抱え込まず、順序と状態を管理する。

担当するのは、Issue の棚卸し、実行順序、作業スレッドへの handoff、Pull Request の状態管理、merge 後の worktree 削除、ローカルブランチ削除、リモートブランチ削除である。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "lineColor": "#c8d2dc", "nodeTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
flowchart TB
    H["人間"]
    C["進行管理スレッド"]
    A["Issue A スレッド"]
    B["Issue B スレッド"]
    P["Pull Request"]

    H <--> C
    C --> A
    C --> B
    A --> P
    B --> P
    P --> C

    classDef human fill:#3a342c,stroke:#d6b17a,color:#fff7ed;
    classDef coordinator fill:#2f3a46,stroke:#9fb3c8,color:#f5f7fa;
    classDef worker fill:#2b4038,stroke:#9cc7b0,color:#f2fbf7;
    class H human;
    class C coordinator;
    class A,B,P worker;
```

作業スレッドへ渡す情報は、対象 Issue、合意済み仕様、確認方法、対象 worktree、触ってよい範囲、merge 順序に絞る。

## 7. sandbox とネットワーク

Codex の実行環境は、この運用の前提になる。

`Workspace write` で書き込み可能範囲が本体 repo だけの場合、sibling worktree を作っても、その worktree を編集できないことがある。また、ネットワークアクセスが無効な場合は、Issue の最新取得、Wiki の clone、push、Pull Request 作成、チェック結果確認が止まる。

進行管理スレッドの Codex が worktree と作業ブランチを作成し、その後に各作業スレッドへ渡す。

worktree は Codex の書き込み可能範囲内に置く。sibling ディレクトリが sandbox 外になる設定では削除や後片付けができなくなるため、本体リポジトリ内の gitignore 済み領域、たとえば `tmp/worktrees/` を標準の置き場所にする。

ネットワークアクセスを必要とする push、Pull Request 作成、チェック確認、Wiki 更新は、Codex のネットワークアクセスが有効な環境で Codex が行う。ネットワークアクセスが無効な場合は、進行管理スレッドが未実行の操作と必要な設定を人間へまとめて報告する。

承認ポリシーが `Never` の場合は、途中で権限昇格を依頼できない。実行前に、どこまで Codex に任せるかを決めておく。

## 8. Pull Request と後片付け

各作業スレッドは、自分の Issue の Pull Request を作る。

進行管理スレッドは、Pull Request ごとにチェック状態、レビュー状態、Codex Review の最終チェック、rebase の必要性、merge 順序を管理する。各作業スレッドは、fresh review と intent review が OK になった差分を Pull Request へ出し、push 反応型の Codex Review が有効な場合は PR 上の最終チェックとして監視する。

Codex Review の問題コメントが妥当なら、該当 review comment に +1 reaction を付けて修正へ戻り、修正後に fresh review と intent review を再実施してから再 push する。妥当でない指摘には -1 reaction を付け、人間へ相談する。

同じ領域を触る Pull Request が複数ある場合は、先に merge するものを決め、後続 Pull Request は `main` を取り込んで再検証する。

人間から「merge しました」と連絡を受けたら、進行管理スレッドが primary repo worktree で担当 worktree の状態を確認し、main の最新化、worktree 削除、ローカルブランチ削除、リモートブランチ削除、worktree prune、全体の完了確認を行う。対象 Issue の worktree 内では後片付けコマンドを実行しない。

進行管理スレッドは、未 merge の差分や未 push の変更がある場合に状態を報告して削除を止める。対象 Pull Request と対象ブランチが merge 済みであることを確認してから、worktree とブランチを削除する。

worktree 削除が `.git/worktrees/` の権限で止まった場合は、同じ削除コマンドを承認付きで再実行する。

## 9. まとめ

このフローは、複数 Issue を同時に進めるための運用である。

- 最初に Issue を棚卸しし、close 候補と実装対象を分ける
- 並列化できるかは、変更対象と依存関係で判断する
- 1 Issue ごとに worktree、作業ブランチ、Codex スレッドを分ける
- 進行管理スレッドは実装詳細を抱え込まず、順序と状態を管理する
- merge 後の worktree とブランチは進行管理スレッドが片付ける
- sandbox とネットワーク設定で、Codex に任せられる範囲が変わる

詳細な手順やコマンドは、本体リポジトリ側の `docs/technical/parallel-issue-workflow.md` を正本とする。

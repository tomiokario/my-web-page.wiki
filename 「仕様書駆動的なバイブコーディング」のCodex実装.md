本記事では「[仕様書駆動的なバイブコーディング - TOMIOKARIO](https://scrapbox.io/tomiokario/%E4%BB%95%E6%A7%98%E6%9B%B8%E9%A7%86%E5%8B%95%E7%9A%84%E3%81%AA%E3%83%90%E3%82%A4%E3%83%96%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)」を、Codex のマルチエージェント運用としてどう考えるかを大まかに整理する。

ここでは全体の方針と役割分担を説明する。詳細を確認したい場合は、本体リポジトリ側の運用定義や実装を見る。

## 1. ねらい

この運用のねらいは、AI に実装を任せる範囲を広げつつ、人間が大事にしている意図を落とさないことである。

そのために、作業を次の 5 つに分ける。

1. 何を作るかを人間と合意する
2. 何を見て確認するかを決める
3. 実装と機械的なレビューを回す
4. 人間の意図に合っているかを確認する
5. PR 上の Codex Review を最終チェックとして受ける

ポイントは、実装の正しさを見る review と、人間の意図に合っているかを見る review を分け、その後で PR 上の Codex Review を独立した最終チェックに置くことにある。

## 2. 全体像

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "actorBkg": "#2f3a46", "actorBorder": "#9fb3c8", "actorTextColor": "#f5f7fa", "lineColor": "#c8d2dc", "signalColor": "#c8d2dc", "signalTextColor": "#f5f7fa", "noteBkgColor": "#3a342c", "noteTextColor": "#fff7ed", "loopTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant Q as 質問AI
    participant I as 実装AI
    participant F as fresh reviewer
    participant T as intent reviewer
    participant C as Codex Review

    rect rgb(47,58,70)
        Note over H,O: 1. 仕様合意
        H->>O: ラフな要望
        O->>Q: 論点整理の依頼
        Q-->>O: 質問案
        O->>H: 質問と確認
        H-->>O: 合意
    end

    rect rgb(42,58,72)
        Note over O,I: 2. 確認の準備
        O->>I: 合意済み仕様と確認の仕方
    end

    rect rgb(43,64,56)
        Note over I,F: 3. 実装と fresh review
        loop 差分が要求を満たすまで
            I-->>F: 差分と確認結果
            F-->>I: 指摘または OK
        end
    end

    rect rgb(58,50,72)
        Note over O,T: 4. intent review
        O->>T: 人間の意図と差分
        T-->>O: 趣旨適合の確認
    end

    rect rgb(59,64,72)
        Note over O,C: 5. PR 上の Codex Review
        O->>C: fresh review と intent review 後の push
        C-->>O: thumbs-up または問題コメント
        O->>H: 変更内容と確認結果
        H-->>O: OK または修正依頼
    end
```

## 3. 仕様合意

最初に、人間の要望をそのまま実装へ流さず、質問AIで論点を整理する。

質問AIの役割は、足りない前提や曖昧な表現を見つけ、親オーケストレータへ質問案として返すことである。人間との対話窓口は親オーケストレータだけが持つ。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "actorBkg": "#2f3a46", "actorBorder": "#9fb3c8", "actorTextColor": "#f5f7fa", "lineColor": "#c8d2dc", "signalColor": "#c8d2dc", "signalTextColor": "#f5f7fa", "noteBkgColor": "#3a342c", "noteTextColor": "#fff7ed", "loopTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant Q as 質問AI

    H->>O: やりたいこと
    loop 合意できるまで
        O->>Q: 論点整理
        Q-->>O: 質問案
        O->>H: 質問
        H-->>O: 回答
    end
    O->>H: 仕様案
    H-->>O: 合意
```

## 4. 確認の仕方

合意した仕様は、実装前に「何を見れば十分と言えるか」へ変換する。

その見方は、変更の種類によって変わる。見た目、処理、データ、文章では、それぞれ安心できる材料が違うからである。

ここで大事なのは、変更の性質に合う確認を選び、実装後の review が見る材料をそろえることである。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "lineColor": "#c8d2dc", "nodeTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
flowchart LR
    A["合意済み仕様"]
    B["変更の種類"]
    C["確認の仕方"]
    D["実装"]
    E["確認結果"]
    F["fresh review"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    classDef main fill:#2f3a46,stroke:#9fb3c8,color:#f5f7fa;
    classDef point fill:#3a342c,stroke:#d6b17a,color:#fff7ed;
    classDef done fill:#2b4038,stroke:#9cc7b0,color:#f2fbf7;
    class A,B,D,F main;
    class C point;
    class E done;
```

## 5. 実装と fresh review

実装AIは、合意済み仕様と確認の仕方に沿って実装する。

fresh review は、実装の経緯を深く引き継がず、差分が要求を満たしているかを確認する。これにより、作業者の思い込みや会話の流れに引っ張られにくい review になる。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "actorBkg": "#2f3a46", "actorBorder": "#9fb3c8", "actorTextColor": "#f5f7fa", "lineColor": "#c8d2dc", "signalColor": "#c8d2dc", "signalTextColor": "#f5f7fa", "noteBkgColor": "#3a342c", "noteTextColor": "#fff7ed", "loopTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
sequenceDiagram
    participant I as 実装AI
    participant F as fresh reviewer

    loop OK が出るまで
        I-->>F: 差分と確認結果
        F-->>I: 指摘または OK
        I-->>I: 必要なら修正
    end
```

## 6. intent review

intent review は、人間との対話で得た意図をもとに、できあがった変更が本当に趣旨に合っているかを見る。

fresh review が「要求と差分の整合」を見るのに対して、intent review は「人間が重視していたこととの整合」を見る。ここで、実装中に人間が補正した点も確認対象に入る。

intent review で趣旨とのずれが見つかった場合は、その指摘を実装へ戻し、修正後に fresh review をもう一度通す。差分の整合を確認し直してから、改めて intent review へ進む。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "actorBkg": "#2f3a46", "actorBorder": "#9fb3c8", "actorTextColor": "#f5f7fa", "lineColor": "#c8d2dc", "signalColor": "#c8d2dc", "signalTextColor": "#f5f7fa", "noteBkgColor": "#3a342c", "noteTextColor": "#fff7ed", "loopTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant I as 実装AI
    participant F as fresh reviewer
    participant T as intent reviewer

    O->>T: 人間の意図と差分
    alt 趣旨に合っている
        T-->>O: OK
    else 趣旨とのずれがある
        T-->>O: 指摘
        O->>I: 指摘を反映して修正
        I->>F: 差分と確認結果
        F-->>I: 指摘または OK
        I-->>O: fresh review 後の差分
        O->>T: 再確認
    end
    O->>H: 変更内容と確認結果
    H-->>O: OK または修正依頼
```

## 7. PR 上の Codex Review

PR 上の Codex Review は、fresh review と intent review の後に行う最終チェックとして扱う。push 反応型の Codex Review が有効な Pull Request では、intent review が OK になった差分を push し、GitHub 上の反応とコメントを監視する。

問題コメントが届いた場合は、親オーケストレータが内容を判断する。妥当な指摘には該当 review comment へ +1 reaction を付け、修正、検証、fresh review、intent review、再 push へ戻る。妥当でない指摘には -1 reaction を付け、その時点で人間へ相談する。thumbs-up reaction が確認でき、未対応の妥当なコメントが残っていなければ、PR 作成と Codex Review 完了を人間へ報告する。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "lineColor": "#c8d2dc", "nodeTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
flowchart TB
    A["fresh review と intent review が OK"]
    B["PR へ push"]
    C["Codex Review を監視"]
    D{"問題コメント"}
    E["修正"]
    F["検証"]
    G["fresh review"]
    H["intent review"]
    I["再 push"]
    J["人間へ相談"]
    K["完了を報告"]

    A --> B
    B --> C
    C --> D
    D -- "妥当" --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> C
    D -- "妥当でない" --> J
    D -- "問題なし" --> K

    classDef main fill:#2f3a46,stroke:#9fb3c8,color:#f5f7fa;
    classDef review fill:#2b4038,stroke:#9cc7b0,color:#f2fbf7;
    classDef point fill:#3a342c,stroke:#d6b17a,color:#fff7ed;
    classDef done fill:#394150,stroke:#b8c4d0,color:#f5f7fa;
    class A,B,C,E,F,I main;
    class G,H review;
    class D,J point;
    class K done;
```

## 8. 役割分担

この運用では、親オーケストレータが全体の窓口を持つ。

質問AI、実装AI、reviewer はそれぞれの役割に集中する。人間との会話や対外的な説明は、親オーケストレータに集約する。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#1f2933", "primaryColor": "#2f3a46", "primaryBorderColor": "#9fb3c8", "primaryTextColor": "#f5f7fa", "textColor": "#f5f7fa", "lineColor": "#c8d2dc", "nodeTextColor": "#f5f7fa", "edgeLabelBackground": "#1f2933"}}}%%
flowchart TB
    H["人間"]
    O["親オーケストレータ"]
    Q["質問AI"]
    I["実装AI"]
    F["fresh reviewer"]
    T["intent reviewer"]

    H <--> O
    O --> Q
    O --> I
    O --> F
    O --> T

    classDef human fill:#3a342c,stroke:#d6b17a,color:#fff7ed;
    classDef orchestrator fill:#2f3a46,stroke:#9fb3c8,color:#f5f7fa;
    classDef agent fill:#2b4038,stroke:#9cc7b0,color:#f2fbf7;
    class H human;
    class O orchestrator;
    class Q,I,F,T agent;
```

## 9. まとめ

このフローは、AI に任せる作業を増やしながら、人間の意図を最後まで残すための分担である。

- 仕様は人間と合意してから実装する
- 何を見て確認するかは変更内容に合わせて決める
- fresh review は差分の整合を見る
- intent review は人間の意図との整合を見る
- PR 上の Codex Review は intent review 後の最終チェックとして扱う
- 人間との窓口は親オーケストレータに集約する

詳細な運用定義や入出力契約は、本体リポジトリ側を正本とする。

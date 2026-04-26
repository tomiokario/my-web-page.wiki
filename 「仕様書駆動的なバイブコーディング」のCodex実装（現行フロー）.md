本記事では「[仕様書駆動的なバイブコーディング - TOMIOKARIO](https://scrapbox.io/tomiokario/%E4%BB%95%E6%A7%98%E6%9B%B8%E9%A7%86%E5%8B%95%E7%9A%84%E3%81%AA%E3%83%90%E3%82%A4%E3%83%96%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)」を、Codex のマルチエージェント運用としてどう考えるかを大まかに整理する。

ここでは全体の方針と役割分担を説明する。詳細を確認したい場合は、本体リポジトリ側の運用定義や実装を見る。

## 1. ねらい

この運用のねらいは、AI に実装を任せる範囲を広げつつ、人間が大事にしている意図を落とさないことである。

そのために、作業を次の 4 つに分ける。

1. 何を作るかを人間と合意する
2. 何を見て確認するかを決める
3. 実装と機械的なレビューを回す
4. 最後に人間の意図に合っているかを確認する

ポイントは、実装の正しさを見る review と、人間の意図に合っているかを見る review を分けることにある。

## 2. 全体像

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "actorBkg": "#ffffff", "actorBorder": "#64748b", "actorTextColor": "#1f2937", "lineColor": "#475569", "signalColor": "#475569", "signalTextColor": "#1f2937", "noteBkgColor": "#fff7ed", "noteTextColor": "#1f2937", "loopTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant Q as 質問AI
    participant I as 実装AI
    participant F as fresh reviewer
    participant T as intent reviewer

    rect rgb(234,242,255)
        Note over H,O: 1. 仕様合意
        H->>O: ラフな要望
        O->>Q: 論点整理の依頼
        Q-->>O: 質問案
        O->>H: 質問と確認
        H-->>O: 合意
    end

    rect rgb(224,242,254)
        Note over O,I: 2. 確認の準備
        O->>I: 合意済み仕様と確認の仕方
    end

    rect rgb(236,253,245)
        Note over I,F: 3. 実装と fresh review
        loop 差分が要求を満たすまで
            I-->>F: 差分と確認結果
            F-->>I: 指摘または OK
        end
    end

    rect rgb(253,242,248)
        Note over O,H: 4. intent review と最終判断
        O->>T: 人間の意図と差分
        T-->>O: 趣旨適合の確認
        O->>H: 変更内容と確認結果
        H-->>O: OK または修正依頼
    end
```

## 3. 仕様合意

最初に、人間の要望をそのまま実装へ流さず、質問AIで論点を整理する。

質問AIの役割は、足りない前提や曖昧な表現を見つけ、親オーケストレータへ質問案として返すことである。人間との対話窓口は親オーケストレータだけが持つ。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "actorBkg": "#ffffff", "actorBorder": "#64748b", "actorTextColor": "#1f2937", "lineColor": "#475569", "signalColor": "#475569", "signalTextColor": "#1f2937", "noteBkgColor": "#fff7ed", "noteTextColor": "#1f2937", "loopTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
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
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "lineColor": "#475569", "nodeTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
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

    classDef main fill:#eaf2ff,stroke:#5b7ea6,color:#1f2937;
    classDef point fill:#fff7ed,stroke:#c08457,color:#1f2937;
    classDef done fill:#ecfdf5,stroke:#4d9475,color:#1f2937;
    class A,B,D,F main;
    class C point;
    class E done;
```

## 5. 実装と fresh review

実装AIは、合意済み仕様と確認の仕方に沿って実装する。

fresh review は、実装の経緯を深く引き継がず、差分が要求を満たしているかを確認する。これにより、作業者の思い込みや会話の流れに引っ張られにくい review になる。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "actorBkg": "#ffffff", "actorBorder": "#64748b", "actorTextColor": "#1f2937", "lineColor": "#475569", "signalColor": "#475569", "signalTextColor": "#1f2937", "noteBkgColor": "#fff7ed", "noteTextColor": "#1f2937", "loopTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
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

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "actorBkg": "#ffffff", "actorBorder": "#64748b", "actorTextColor": "#1f2937", "lineColor": "#475569", "signalColor": "#475569", "signalTextColor": "#1f2937", "noteBkgColor": "#fff7ed", "noteTextColor": "#1f2937", "loopTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant T as intent reviewer

    O->>T: 人間の意図と差分
    T-->>O: 趣旨適合の確認
    O->>H: 変更内容と確認結果
    H-->>O: OK または修正依頼
```

## 7. 役割分担

この運用では、親オーケストレータが全体の窓口を持つ。

質問AI、実装AI、reviewer はそれぞれの役割に集中する。人間との会話や対外的な説明は、親オーケストレータに集約する。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#f8fafc", "primaryColor": "#eaf2ff", "primaryBorderColor": "#5b7ea6", "primaryTextColor": "#1f2937", "textColor": "#1f2937", "lineColor": "#475569", "nodeTextColor": "#1f2937", "edgeLabelBackground": "#f8fafc"}}}%%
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

    classDef human fill:#fff7ed,stroke:#c08457,color:#1f2937;
    classDef orchestrator fill:#eaf2ff,stroke:#5b7ea6,color:#1f2937;
    classDef agent fill:#ecfdf5,stroke:#4d9475,color:#1f2937;
    class H human;
    class O orchestrator;
    class Q,I,F,T agent;
```

## 8. まとめ

このフローは、AI に任せる作業を増やしながら、人間の意図を最後まで残すための分担である。

- 仕様は人間と合意してから実装する
- 何を見て確認するかは変更内容に合わせて決める
- fresh review は差分の整合を見る
- intent review は人間の意図との整合を見る
- 人間との窓口は親オーケストレータに集約する

詳細な運用定義や入出力契約は、本体リポジトリ側を正本とする。

本記事では「[仕様書駆動的なバイブコーディング - TOMIOKARIO](https://scrapbox.io/tomiokario/%E4%BB%95%E6%A7%98%E6%9B%B8%E9%A7%86%E5%8B%95%E7%9A%84%E3%81%AA%E3%83%90%E3%82%A4%E3%83%96%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)」をCodexのマルチエージェントの仕組みで実装する方法を記述する．

> 2026-04-20版

## 1. 概要

このやり方では、全体を次の 3 つのブロックで考える。

1. Issue作成
2. fresh review
3. intent review

そして、それぞれを次のように運用する。

- Issue作成は Human-in-the-loop で進める
- fresh review は Human-out-of-the-loop の実装ループの中で回す
- intent review は Human-on-the-loop の確認ループの中で回す

ここで重要なのは、review を 1 つにまとめない点である。

- fresh review は、Issue・関連コメント・差分という二次情報を見る review である
- intent review は、人間との対話で得た一次情報を見る review である

intent reviewの価値は、実装上の都合から外れて、ユーザーへのインタビューという一次情報にある趣旨に沿う判断を行うことにある。  
そのため、二次情報を見る fresh review と、一次情報を見る intent review を分けて運用する。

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
        Note over H,O: 1. Issue作成
        H->>O: ラフな要望
        loop 仕様が固まるまで
            O->>Q: 現時点の要望と制約
            Q-->>O: 質問案
            O->>H: 質問
            H-->>O: 回答
        end
        O->>H: Issue案
        H-->>O: 合意
    end

    rect rgb(245,255,245)
        Note over O,I: 2. 実装とfresh review
        O->>I: 合意済みIssue
        loop fresh reviewがOKになるまで
            I->>F: Issue・関連コメント・差分
            F-->>I: findings または OK
            I->>I: 実装・修正・テスト
        end
        I-->>O: PR・差分・検証結果
    end

    rect rgb(255,245,245)
        Note over O,H: 3. intent reviewと最終判断
        loop 人間がOKと判断するまで
            O->>T: 一次情報handoff・差分
            T-->>O: 趣旨適合確認
            O->>H: 報告・相談
            H-->>O: OK または 修正依頼
            O->>I: 必要なら修正依頼
            I-->>O: 修正結果
        end
    end
```

## 3. Issue作成

### 3.1 位置づけ

Issue作成は Human-in-the-loop で進める。

この段階では、人間が注意を払いながら、やりたいことを説明し、質問に答え、Issue の内容に合意する。  
ここで質問AIは、仕様としての不足を洗いつつ、人間が求めているものを掘り出す役割を持つ。

### 3.2 役割

- 人間は、ラフな要望を出し、質問に答え、Issue に合意する
- 親オーケストレータは、人間との対話窓口を持ち、質問AIへの依頼と Issue 化を担当する
- 質問AIは、不足仕様を洗い出し、質問案を親オーケストレータへ返す

サブエージェントである質問AIは人間へ直接質問できないため、対話窓口は親オーケストレータが持つ。

### 3.3 ループ

Issue作成では、次の loop を回す。

1. 人間がラフな要望を出す
2. 質問AIが不足仕様を見つける
3. 親オーケストレータが人間に質問する
4. 人間が答える
5. まだ曖昧なら、もう一度質問する
6. 十分に固まったら Issue 案を作る
7. 人間が合意する

```mermaid
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant Q as 質問AI

    H->>O: ラフな要望
    loop Issueが固まるまで
        O->>Q: 現時点の要望・制約
        Q-->>O: 質問案
        O->>H: 質問
        H-->>O: 回答
    end
    O->>H: Issue案
    H-->>O: 合意
```

## 4. fresh review

### 4.1 位置づけ

fresh review は Human-out-of-the-loop の実装ループの中で回す。

この段階では、合意済み Issue を前提として、実装AIが実装し、それを fresh reviewer が確認する。  
人間は原則としてここでは張り付かない。

fresh review が見るのは二次情報である。

- Issue 本文
- 関連コメント
- 現在の差分

実装経緯や長い会話文脈は渡さない。  
あえて文脈を持たないことで、要求充足、回帰、確認不足を fresh な目で見やすくする。

### 4.2 役割

- 実装AIは、Issue に沿って実装し、修正し、テストする
- fresh reviewer は、Issue・関連コメント・差分だけを見て、技術的な未達や回帰を確認する

fresh reviewerが行うのは、一次情報にもとづく趣旨確認ではなく、二次情報にもとづく技術的な整合確認である。

### 4.3 ループ

fresh review では、次の loop を回す。

1. 実装AIが実装する
2. fresh reviewer に Issue と差分を渡す
3. 指摘が返る
4. 実装AIが修正する
5. 別の fresh reviewer で再確認する
6. OK が出るまで繰り返す

```mermaid
sequenceDiagram
    participant O as 親オーケストレータ
    participant I as 実装AI
    participant F1 as fresh reviewer 1
    participant F2 as fresh reviewer 2

    O->>I: 合意済みIssue
    loop fresh reviewでOKが出るまで
        I->>F1: Issue・関連コメント・差分
        F1-->>I: findings または OK
        I->>I: 修正・テスト
        I->>F2: 更新後差分
        F2-->>I: findings または OK
    end
    I-->>O: PR・差分・検証結果
```

## 5. intent review

### 5.1 位置づけ

intent review は Human-on-the-loop の確認ループの中で回す。

ここがインタビューを活かした趣旨と実装の整合性の確認、という発想の中核に一番近い。  
この発想は、一次情報 handoff を使った intent review として実装されている。

intent review が見るのは二次情報ではなく、一次情報である。

- 人間との対話の中で何が言われたか
- 人間が本当に重視していたことは何か
- Issue に十分には落ちていない優先順位は何か
- 要約すると落ちやすいニュアンスは何か

### 5.2 一次情報 handoff

intent review では、単なる短い要約ではなく、一次情報 handoff を使う。

少なくとも次のようなものが必要になる。

- `handoff_id`
- 元会話の所在
- 参照元つき引用
- 決定ログ
- 人間が明示した優先順位
- NG 条件

重要なのは、要点だけに潰した summary を見るのではなく、参照元に戻れる形で一次情報を保持することである。  
要約してしまうと、それはもう一次情報ではない。

### 5.3 役割

- 親オーケストレータは、一次情報 handoff を保持し、それを intent reviewer に渡す
- intent reviewer は、一次情報 handoff と差分を見て、趣旨に沿っているか確認する
- 人間は、その結果を見て最終判断する

### 5.4 ループ

intent review では、次の loop を回す。

1. fresh review が OK になる
2. 親オーケストレータが一次情報 handoff を intent reviewer に渡す
3. intent reviewer が趣旨適合を確認する
4. 親オーケストレータが人間に報告する
5. 人間が OK / NG を判断する
6. NG なら実装AIに戻して修正（& 再度のfresh review）を行う
7. 修正後に再び intent review を行う
8. 人間が OK と判断するまで繰り返す

```mermaid
sequenceDiagram
    participant H as 人間
    participant O as 親オーケストレータ
    participant T as intent reviewer
    participant I as 実装AI

    loop 人間がOKと判断するまで
        O->>T: 一次情報handoff・差分
        T-->>O: 趣旨適合確認
        O->>H: 報告・相談
        H-->>O: OK または 修正依頼
        O->>I: 必要なら修正依頼
        I-->>O: 修正結果
    end
```

## 6. 人間が張り付く時間と、目を離せる時間

この構成にすると、人間の関与タイミングがかなり明確になる。

### 6.1 Human-in-the-loop で張り付く

Issue作成では、人間が画面に張り付く。

- ラフな要望を出す
- 質問に答える
- Issue に合意する

### 6.2 Human-out-of-the-loop で目を離せる

fresh review を含む実装ループでは、人間は基本的に目を離せる。

- 実装AIが進める
- fresh reviewer が二次情報 review を行う
- 問題がなければ PR まで進む

### 6.3 Human-on-the-loop で戻る

intent review と最終判断では、人間が再び loop に入る。

- 一次情報にもとづく趣旨確認の結果を見る
- 本当に merge してよいか判断する
- 必要なら修正を返す

## 7. まとめ

この構成では、全体を

1. Issue作成
2. fresh review
3. intent review

の 3 ブロックで捉える。

そして、それぞれを

- Issue作成は Human-in-the-loop で進める
- fresh review は Human-out-of-the-loop の実装ループの中で回す
- intent review は Human-on-the-loop の確認ループの中で回す

という形で整理する。

この分け方にすると、

- 仕様書作りは Human-in-the-loop
- 実装（+ fresh review）は Human-out-of-the-loop
- レビュー（= intent review） は Human-on-the-loop

という見通しを保ったまま、review の中身だけを

- 二次情報を見る fresh review
- 一次情報を見る intent review

に分けて考えられる。

## 補足

### A1: PRをissue作成AIと相談しながらレビューしたい場合

intent review後に生成されたPRをissue作成時のコンテクストを持つAIとレビューしたい場合
- fork機能を使うと，issue作成のためのインタビュー直後の状態のスレッドを復元・複製できる．
- この続きからPRが届いたことを告げて確認させることで，インタビュー直後のコンテクストに則った再確認を手動で行える．

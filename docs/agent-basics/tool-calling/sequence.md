# 02-2-1. 実行フロー

## シーケンス図

```mermaid
sequenceDiagram
    actor U as User
    participant A as Agent
    participant M as Model
    participant T as Tool
    U->>A: 在庫を確認する
    A->>M: リクエスト
    M-->>A: ツール呼び出し要求
    A->>T: get_stock(A001)
    T-->>A: 12
    A->>M: ツールの実行結果
    M-->>A: 応答
    A-->>U: 在庫は12個です
```

## 処理の詳細

### 1. 処理の判断

モデルが在庫を確認するためのツールを要求します。

### 2. ツールの実行

アプリケーション側でツールを実行し、結果をモデルに返します。

### 3. 応答の生成

モデルが取得した情報をもとに応答を生成します。

## 関連ページ

[アーキテクチャ](../architecture.md)に戻る。

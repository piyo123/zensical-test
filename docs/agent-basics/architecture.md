# 02-1. アーキテクチャ

## 構成要素

| 要素 | 役割 |
| --- | --- |
| User | 依頼を入力 |
| Agent | 処理を調整 |
| Model | 次の処理を判断 |
| Tool | 外部機能を実行 |

## アーキテクチャ図

```mermaid
flowchart LR
    User[User] --> Agent[Agent]
    Agent <--> Model[Model]
    Agent <--> Tool[Tool]
```

### 図の説明

エージェントがモデルとツールを連携させ、ユーザーへの応答を組み立てます。

## 関連ページ

[02-2. Tool Calling](tool-calling/index.md)

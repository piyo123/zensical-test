# 01-1. 検証環境

## 構成

| コンポーネント | 用途 |
| --- | --- |
| Python | ビルド実行環境 |
| Zensical | Markdownから静的サイトを生成 |
| GitHub | ソース管理 |
| GitHub Pages | 生成したサイトの公開 |

## インストール例

### 仮想環境の準備

```powershell
python -m venv .venv-docs
.\.venv-docs\Scripts\Activate.ps1
python -m pip install zensical
```

### 確認

```powershell
python -m pip show zensical
```

## 次のステップ

[01-2. 基本操作](basic-usage.md)へ進みます。

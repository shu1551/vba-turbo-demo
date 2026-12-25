# VBAターボ・エンジン 体験デモブック（売上サンプル表）

64bit 純 VBA ＋ WebView2 で動く HTML フォーム基盤「VBAターボ・エンジン（`TurboWV2`）」の体験用サンプルブックです。
Python・外部 DLL・アドインのインストールは不要で、この `.xlsm` ファイル 1 冊だけで以下を体験できます。

- **売上分析ダッシュボード**（KPI カード 4 枚・クリック絞り込みグラフ・リアルタイム検索・ダークモード切替）
- **売上管理フォーム**（表から自動生成した検索・編集・新規追加フォーム）
- **体験メニュー（`Ctrl + Shift + M`）**

## ワンクリックダウンロード
- [売上サンプル表.xlsm をダウンロード](https://github.com/shu1551/vba-turbo-demo/raw/main/%E5%A3%B2%E4%B8%8A%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E8%A1%A8.xlsm)

## 使い方（64bit 版 Windows の Excel 専用）
1. ダウンロードした `売上サンプル表.xlsm` を右クリック →「プロパティ」→ 下部の **「許可する（ブロックの解除）」** にチェックを入れて OK
2. 64bit 版 Windows の Excel で開き、上部バーの **「コンテンツの有効化」** を押す
3. **`Ctrl + Shift + M`** を押す（またはシート右上の **青・水色・緑のボタン** を押す）と、HTML フォームが即起動します

> ※ 32bit 版 Excel・Mac 版 Excel では動作しません（WebView2 ランタイムは Windows 11 に標準搭載されています）。

## 本体リポジトリ
- [shu1551/shu-excel-manager](https://github.com/shu1551/shu-excel-manager)

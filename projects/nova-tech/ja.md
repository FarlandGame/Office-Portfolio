# NOVA TECH · 編集を前提にしたレポート 📄📊

[English](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/en.md) · [فارسی](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/fa.md) · [日本語](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ja.md) · [Русский](https://github.com/FarlandGame/Office-Portfolio/blob/main/projects/nova-tech/ru.md)

![NOVA TECH](https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/promotion/ja/cover.png)

**3週間**かけて制作した、文書デザインとWordの構造設計を示す作品です。英語の年次報告書に、編集可能なグラフ、統一スタイル、ナビゲーション、独立したテンプレートを組み合わせました。**Bardiya Alizadeh（Kabir）· Farland_game。**

> NOVA TECH、役員、企業データはすべて架空です。実在企業からの依頼や事業実績を示す資料ではなく、ポートフォリオ用の制作物です。

> 新しいクエスト：目次にも表紙と同じくらい働いてもらおう。📄✨

## この作品が示す技術

| | |
|:--|:--|
| **文書デザイン** | 24ページ（縦22・横2）。ネイビー、ティール、クリームを用い、文字と表のスタイルを統一。 |
| **Wordの構造** | 10セクション、NTスタイル、自動目次と一覧、SEQキャプション、REF相互参照、文書プロパティのフィールド、見出し連動ヘッダー。 |
| **グラフと図** | Wordのネイティブグラフ10個と埋め込みExcelブック10個。グループ化したベクター図13個、レイアウト用を含むWord表23個。 |
| **再利用テンプレート** | 独立したDOTXに40個のコンテンツコントロール。7種類の文書情報に対応するXML連携コントロール38個と本文用2個。 |
| **データの更新** | 8シートのExcelモデル、検証数式、明示的に実行するグラフ更新ツール。同梱QA記録では25項目の検証が合格。 |

## 閲覧とダウンロード

- [完全な原本パッケージ · ZIP · 6.80 MB](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_2026_FINAL.zip)

- [原本レポートを読む · PDF · 24ページ](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.pdf)

- [編集可能なレポート · DOCX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Annual_Performance_Report_2026_V4.docx)

- [再利用テンプレート · DOTX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Professional_Report_Template.dotx)

- [マスターデータ · XLSX](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Master_Data_2026.xlsx)

- [設計事例 · PDF · 3ページ](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Word_Engineering_Case_Study.pdf)

- [同梱QA報告書 · PDF · 4ページ](https://github.com/FarlandGame/Office-Portfolio/releases/download/nova-tech-2026-v4/NOVA_TECH_Final_QA_Report.pdf)

## 実際のページ

提供されたWord出力PDFから作成した実ページのプレビューです。英語の原本文書は変更せず、ポートフォリオの紹介文のみを翻訳しています。画像をクリックすると拡大できます。

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-01-thumb.jpg" width="330" alt="ページ 1 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-11-thumb.jpg" width="330" alt="ページ 11 / 24"></a></p>

<p><a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-16-thumb.jpg" width="330" alt="ページ 16 / 24"></a> <a href="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22.jpg"><img src="https://raw.githubusercontent.com/FarlandGame/Office-Portfolio/main/assets/nova-tech/report/page-22-thumb.jpg" width="330" alt="ページ 22 / 24"></a></p>

**[全24ページを見る](gallery.ja.md)**

## 編集可能な仕組み

想定する編集環境は**Windows版Word・Excelデスクトップ**です。最初にPDFを読み、DOCXのコピーでスタイル、グラフ、フィールドを確認してください。DOTXから新規文書を作ると、文書情報のコントロールを試せます。テンプレートにはAptosフォントのインストールが必要です。

完全ZIPには `DATA_REFRESH_README.txt`、`Refresh_Charts.cmd`、`Sync_Report_Charts.ps1` が含まれます。Excelモデルの編集後にPowerShellツールを実行すると、25個の検証セルを確認し、10個のグラフデータを**別の確認用DOCX**へ転送します。ライブリンクではありません。CMDは当該プロセスの実行ポリシーを変更してPowerShellを呼び出します。実行前にスクリプトを確認してください。

更新対象は**グラフのみ**です。表、KPIカード、本文は手作業で整合させ、フィールドと改ページを確認してPDFを再出力します。テンプレートの文書情報コントロールは、財務数値やすべての日付を書き換えるものではありません。

## 検証の範囲

公開時にはOOXML構造、レポート全24ページと補足PDFの7ページ、ZIP整合性、同梱チェックサム、PDFの38個のしおりと44個の内部リンク注釈を独立に確認しました。ZIP内の20ファイルは、提供されたFinalフォルダーとバイト単位で一致します。

Word・Excelでの編集、保存と再開、アクセシビリティ、再計算の試験は**同梱QA記録**に基づき、公開時に再実行したものではありません。グラフ変更、スタイル反映、テンプレート再利用、整合性を保ったデータ更新の往復試験を含みます。今回のレンダラーはLibreOfficeを必要としたためDOCXの新規描画は実行できず、Word 2021出力の提供PDFで外観を確認しました。

別のWord環境、Mac・Web版、スクリーンリーダー、正式なPDF/UA・WCAG認証は未検証です。本文を追加するとページ数が変わる場合があります。Wordを中心にExcelとPowerShellを組み合わせた作品であり、Office全製品の習熟を示すものではありません。

[検証資料とファイル整合性](https://github.com/FarlandGame/Office-Portfolio/blob/main/evidence/README.md)

ファイルはポートフォリオの閲覧・確認用に公開しています。追加の再利用ライセンスは付与していません。原作者を明記し、第三者のソフトウェアとフォントの条件を守ってください。

[Office作品一覧へ](https://github.com/FarlandGame/Office-Portfolio/blob/main/docs/README.ja.md) · [GitHub](https://github.com/FarlandGame)

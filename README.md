# UltraGrid ソートの状態をクリアする

UltraGrid の列ヘッダのクリックで行ったソートを、ボタンでクリアして、初回表示時の並びに戻すサンプルです。
`SortedColumns.Clear` でソートの状態を消したあと、`Rows.Refresh` に `RefreshRow.ReloadData` を指定して再読み込みします。

詳しい解説は、KB 記事「[UltraGrid ソートの状態をクリアする](https://kb.jp.infragistics.com/?p=1090)」を参照してください。

## ポイント

- [Form1.cs](UltraGrid_ClearSort/Form1.cs): ボタンのクリックで `Bands[0].SortedColumns.Clear()` と `Rows.Refresh(RefreshRow.ReloadData)` を呼んでいます。

## 実行方法

Visual Studio でソリューション `UltraGrid_ClearSort.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.5 です。
Infragistics Windows Forms v16.2 のアセンブリ (`Infragistics4.*.v16.2`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

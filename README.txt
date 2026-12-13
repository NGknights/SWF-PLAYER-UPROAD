SWF PLAYER

使い方
1. ZIPを展開します。
2. index.html をブラウザで開きます。
3. 「URLから読み込む」または「ファイルをアップロード」を選びます。
4. SWFのURLを入力するか、.swfファイルを選択して読み込みます。

公開方法（GitHub Pages）
1. GitHubで新しいリポジトリを作成します。
2. ZIPを展開した中の index.html をリポジトリの一番上（root）にアップロードします。
3. Settings > Pages を開き、Deploy from a branch を選びます。
4. Branch を main、Folder を / (root) にして Save を押します。
5. 数分後に表示されるURLでサイトを開きます。

注意
- 読み込んだSWFはブラウザ内だけで扱い、サイト側には保存しません。ページを再読み込みすると消えます。
- RuffleをCDNから読み込むため、プレイ時はインターネット接続が必要です。
- URL読み込みは、配信元のCORS設定などにより失敗することがあります。その場合はファイルアップロードを試してください。
- RuffleはFlash互換エミュレーターです。すべてのSWFが完全に動くわけではありません。

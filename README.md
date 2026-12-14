# MultiExposureWeb

スマホ向けの写真合成操作画面。公開リポジトリにはHTMLのみを置き、写真は非公開の MultiExposure に保存します。

## GitHub Pages

Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.

公開先（設定後）: https://glassdogtenniss.github.io/MultiExposureWeb/

## 接続

GitHubの fine-grained personal access token を作り、対象を MultiExposure のみに限定し、Contents: Read and write を付けます。トークンはページのメモリにだけ保持し、リロードで消えます。公開ソースやURLに書かないでください。公開ページのコードを信頼できる場合のみ入力してください。

写真2〜40枚を選び、合成するを押します。非公開リポジトリ内に入力と処理依頼を同時にコミットします。PCのworkerが結果をpushすると、処理待ち画面は15秒間隔で確認します。保存ボタンでJPEGを取得できます。

Pagesの公開設定と実機での動作確認は別途必要です。

新規依頼は12種類の出力に対応。結果一覧の「全画像をJPEGで一括保存」で、選択したジョブの全画像を個別のJPEGとしてダウンロードします。過去の6枚出力でも利用できます。ブラウザによる複数ダウンロードの許可が必要な場合があります。各画像の個別保存も可能です。撮影順ではなくファイル選択で渡された順序を使用します。クロマキーは緑・青の背景がある素材向けです。

# apex-circuit
APEX CIRCUIT GP — サポートとプライバシーポリシー

## Mac版のビルド手順

Mac版のソースとゲーム素材はアクセス権のある方のみ取得できます。Apple Silicon搭載MacでXcodeを初回起動し、GitHub CLIをインストールしてから、ターミナルで次を実行してください。

```sh
gh auth login
gh repo clone Hidecade/apex-circuit-mac
cd apex-circuit-mac
./build-mac.command
```

ビルドが完了するとアプリの保存先が表示されます。既にクローン済みの場合は、そのフォルダで `git pull --ff-only` を実行してから再ビルドしてください。素材は初回と更新時に自動で取得します。

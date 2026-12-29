# Podcast for the Sensus（非公式・確認用の試験版）

Volvo の Sensus（IHU 3.2）でポッドキャストを聴くアプリを作るための、個人制作の**確認用アプリ**です。
**0.0.1 はまだ番組を再生できません。** 車から配信元へ通信できるか、音が出るか、ホーム画面に戻っても続くか、中国語とハングルが表示できるかを調べます。
Volvo Cars、番組の配信元とは関係ありません。

**PC上のエミュレーターでは動作しましたが、実車ではまだ確認していません。** 使用は自己責任でお願いします。

## インストール

1. 車に [Homebrew（SPAppstore）](https://github.com/aaayd/SPAppstore) が入っていることが前提です
2. Homebrewの **Repositories** → **Add repository** に次を入力します

       github.com/donaldchi/sensus-podcast/tree/main/car

3. **Podcast** を選んでインストールし、ホーム画面のタイルから開きます

## 使い方（停車中・約5分・最大約10MB）

1. ラジオを鳴らしたまま Podcast を開き、「はじめる」を押して約2分待ちます
2. 「鳴らす」を押し、質問に答えます
3. 音が鳴ったままホームボタンを押し、30秒ほど待ってから Podcast に戻ります
4. 文字の質問に答え、最後の画面を写真に撮ります

## 通信と記録

- Appleの番組検索と、中国・日本・韓国の7番組の配信元へ接続し、番組情報と音声の一部を読み込みます。個人情報は送りません
- 動作ログ（`\HDD3\homebrew\logs\Podcast`）には、接続先・通信の結果・質問への回答が残ります

## ライセンス

[SPAppstore](https://github.com/aaayd/SPAppstore) のコードを使っているため、**非商用限定**です（[LICENSE.md](LICENSE.md)、[NOTICE.md](NOTICE.md)）。

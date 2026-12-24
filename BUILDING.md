# 0.3.1の生成

Windows 11 x64、MSVC 2022 x64開発者環境、Windows SDK、CMake 3.25以上、Ninja、Python 3を用意してください。外部SDKは Blackmagic Switchers SDK 10.4。SDKをこのリポジトリへコピーしません。Windows SDKのMIDLを使用します。

`v0.3.1` を取得し、変更のないソースから生成します。下記のSDKパスを実際の配置先に合わせてください。

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release `
  "-DVTRPON_ATEM_SDK_DIR=C:/SDK/ATEM/Windows"
cmake --build build --target vtr-pon-atem-addon
```

生成先は `build/switcher-addons/` です。本体からは独立して生成します。公開パッケージは[パッケージ生成手順](scripts/README.md)を使います。公開版は0.3.1、IDは `vtr-pon-atem-addon`、契約は `switcher-addon-abi-v1` です。ビルドディレクトリ全体を梱包せず、必要なRelease依存と完成文書だけを収集します。

公開後に同じID・版の内容を置き換えません。修正は新しい版のソース・タグ・パッケージとして提供します。生成物とソースの対応はパッケージ内の `licenses/RELEASE-SOURCE.md` とRelease本文へ記録します。

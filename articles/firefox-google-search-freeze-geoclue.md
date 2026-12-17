---
title: "Linux版FirefoxでGoogle検索すると一時的に固まる原因と対処"
emoji: "🦊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["firefox", "linux", "manjaro", "kde"]
published: true
---

Linux版FirefoxでGoogle検索をすると、ときどきFirefox全体が数十秒ほど固まって勝手に復帰する現象に悩まされていたので備忘録を残しておきます。

## 環境

- Manjaro Linux（KDE Plasma / Wayland）
- Firefox 161.0
- geoclue 2.8.2

## 原因

**位置情報サービス（`geoclue.service`）の起動タイムアウトによる D-Bus 応答待ち**でした。

`journalctl -u geoclue` を確認すると、固まったタイミングで以下のログが出ていました。

```text
systemd[1]: Starting Location Lookup Service...
systemd[1]: geoclue.service: start operation timed out. Terminating.
systemd[1]: geoclue.service: Failed with result 'timeout'.
```

1. `www.google.com` に位置情報の利用を許可している
2. Google検索のたびに、Firefoxが D-Bus 経由で `geoclue.service` を呼び出す
3. 普段は数十msで起動するが、ときどき起動タイムアウト（90秒）が起き、そのあいだ Firefox 側が D-Bus のデフォルトタイムアウト（25秒）まで待たされて固まる

## 解決策

用途に応じて以下のいずれかで回避できます。今回は位置情報自体は残したかったので **1** を採用しました。

1. **Firefox で `geoclue` を経由しないようにする**
   - `about:config` を開き、`geo.provider.use_geoclue` を `false` に変更する
   - ※環境によっては `geoclue` 無効時に現在地が取れないこともあるため、デスクトップPC等で固定位置でもよければ `geo.provider.network.url` に `data:application/json,{"location": {"lat": 35.6812, "lng": 139.7671}, "accuracy": 500.0}` のように任意の座標を設定する方法もあります
2. **Firefox で `google.com` の位置情報許可を外す**
   - 設定 → プライバシーとセキュリティ → 許可設定 → 位置情報 から `https://www.google.com` を削除する
3. **OS側で `geoclue.service` をマスクする（位置情報サービス自体が不要な場合）**
   - `sudo systemctl mask geoclue.service` を実行し、D-Bus経由の呼び出し時に起動待ちせず即エラーで返るようにする

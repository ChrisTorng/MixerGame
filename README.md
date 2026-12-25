# MixerGame 混音遊戲

![操作畫面](docs/project-preview.webp)

[線上遊玩](https://christorng.idv.tw/MixerGame/src/)

調整人聲、吉他、鋼琴、其他、貝斯與鼓組六軌音量，還原隱藏的目標混音並評分。支援播放、原版比較與隨機增益挑戰。

## 開發

```sh
npm install
npm start
npm run build
```

本機 http://localhost:9000/src/，建置輸出至 `dist/`。Windows 亦可執行 `run.cmd`。

新增歌組時在 `songs/[Artist]/[SongName]/` 放入六軌 MP3（vocal、guitar、piano、other、bass、drum），可加波形 PNG；依需要更新 tracksBaseUrl。

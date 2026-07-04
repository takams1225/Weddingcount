# Wedding Countdown Version 1

## 使い方
1. ZIPを解凍
2. GitHubで新規リポジトリ作成
3. `index.html`, `style.css`, `script.js`, `assets/` をそのままアップロード
4. Settings → Pages → Deploy from branch → main / root → Save

## 日付変更
`script.js` の以下を変更します。

```js
const TARGET = new Date('2026-08-08T14:40:00+09:00');
```

## 今回の内容
- 2人が写っている画像を背景に使用
- Takahiro & Moka を1行表示
- リアルタイムカウントダウン
- 流れる金色ライン
- ラインから上に舞うキラキラ
- 下部に 2026.8.8 / 心斎橋セントグレースヴィラ

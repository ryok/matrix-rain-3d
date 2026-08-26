# Matrix Rain 3D — Real Volumetric Ghost

映画『マトリックス』のコードレインを **Three.js / WebGL** で3D空間に再構築したデモ。
r/creativecoding でバズった [3Dコードレイン](https://www.reddit.com/r/creativecoding/comments/1vb2os8/i_made_a_3d_simulation_of_the_matrix_code_rain/) へのオマージュ兼アンサー。

元投稿にはコミュニティから「隠し画像（ゴースト）が *シェーダーを貼った2D面* で、本物の3Dオブジェクトじゃない」という技術批判があった。本実装はそこに応え、ゴーストを **3D陰関数ボリューム** として実装している。視点を回してもゴーストが立体として成立する。

## 差別化した3点

1. **本物の3Dゴースト** — 画像を2D面に貼るのではなく、ハート/トーラス/球の陰関数を頂点シェーダーで評価。実座標の3Dボリューム内で表面近傍の粒子だけを発光させるため、どの角度から見ても立体。
2. **オーディオリアクティブ** — Web Audio `AnalyserNode` の低域エネルギーで落下速度・輝度を駆動。マイク or 音声ファイル対応。無音時は緩やかな自動揺らぎ。
3. **カタカナ字形** — 元祖の半角カナに寄せたグリフをCanvasでアトラス化し、時間で点滅（flicker）。

## 動かし方

```bash
python3 -m http.server 8137
# → http://localhost:8137/index.html
```

依存はCDN配信の Three.js のみ。単一HTMLで完結する。

## 操作

- ドラッグ: 視点回転 / スクロール: ズーム
- HUD: ゴースト形状 / 速度 / 密度 / 自動回転 / マイク・音声ファイル

## 技術メモ

- 描画は `THREE.Points` + カスタム `ShaderMaterial`。1グリフ=1点で数万点をGPUで駆動。
- 落下・グリフ点滅・ゴースト発光をすべて頂点/フラグメントシェーダー内で計算し、CPUは音声解析とuniform更新のみ。
- ゴースト（ハート）は Taubin の3D心臓陰関数 `(x² + 9/4·z² + y² − 1)³ − x²y³ − 9/80·z²y³` を使用。

## ライセンス / クレジット

- 原案リスペクト元: anshs, "I made a 3D simulation of the Matrix code rain" (r/creativecoding) — https://anshs.github.io/matrix-rain/
- 本実装は独自コード。

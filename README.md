# 裏文字エディタ

字幕の各行を手作業で破壊して、架空文字に組み替えるエディタ。

https://e6a998.github.io/ura-moji-editor/

- 部品は字形の輪郭パス＋変形で保持し、切断はブーリアン演算（崩れた部品のみ画像方式）
- 行ごとの透過PNG／SVG書き出し、全行ZIP
- 作業はブラウザ内（localStorage）に自動保存

同梱フォント「源全ゴシック改」は SIL Open Font License 1.1（`LICENSE-font.txt`）。

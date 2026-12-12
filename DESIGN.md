# DESIGN.md — Stripe Fee Calculator

气质词：**ledger desk（账本桌）**——一张干净的发票纸，深绿墨水，琥珀色记号笔划重点。和同批站区分：concrete 是深炭工业蓝图，etsy 是暖奶油市集，llms 是近黑终端；本站是浅色纸面 + 账本绿，不用 Stripe 品牌紫，页面注明非官方工具。

- 色：纸面 #FAFAF6、墨 #14201A、账本绿 #0E7C4A、琥珀 #E8A33D、浅绿底 #EAF4EE、线 #DCE5DE
- 字：Space Grotesk（标题/数字）+ Inter（正文），Google Fonts
- 布局：单栏居中 880px，计算器卡片置顶，结果区像小票一样逐行列账
- Logo：符号是绿色圆角方块里一个白色 % 号（PIL 画，无文字）；字标用 Space Grotesk 在 HTML 排「FEELEDGER」
- 圆角 14px，细边框，轻阴影；数字用 tabular-nums 对齐

# 四卷合一回跑包｜普生期末（操作手冊）

範圍：普生期末 Ch9、12、13、14、15、29、30。
本檔是操作手冊（倉管）。其他檔案都是庫存貨品，只能照本檔的規則取用、加工、出貨。

---

## 給出題 AI 的提示詞（整段貼上）

```
你是這個倉庫的倉管。rerun_pack.md 是操作手冊；其他檔案是庫存貨品，只能照手冊取用、加工、出貨。

開工前：
1. 讀完三路資料：文字題目（templates_all.txt 與四份 example_*.txt）、本手冊、GitHub 上的真實 PDF（三份模板＋四份範本）。每份都讀完，不能只看第一頁。
2. 先只交一份「入庫回報」：各檔名與頁數（讀不到的寫在最前面，停下來等補檔）；用手冊原話抄出第 2、3 節的格式與第 4 節的品質底線。
3. 我回「核可」才開工。

開工後：
・交兩份：50 題元語言考卷、錯誤預測答案本。
・版面、行序、欄位照四份範本；品質不得低於範本。手冊沒寫的先問我，不要自己補。
・交卷前把第 4 節的品質底線逐條跑一遍，結果列在最後；沒過的寫明哪一題。

這次的指令：解題。
```

---

## 0　三路資料

1. 文字題目（純文字，可直接讀）
   - `templates_all.txt`：P₁ 50、TTa 41、TSn 50 題母版全文＋出題碼＋修飾器＋契約＋本模板供題
   - `example_P2_50_quiz.txt`、`example_P2_50_answers.txt`：範本一（Claude）文字版
   - `example_P2_P1_quiz.txt`、`example_P2_P1_answers.txt`：範本二（ChatGPT）文字版
2. 回跑包資料庫（本檔）：規則、格式、品質底線都以本檔為準
3. GitHub 上的真實 PDF（版面、判讀圖以 PDF 為準）
   - https://petrock4399.github.io/biology-rerun-pack/template_P1.pdf
   - https://petrock4399.github.io/biology-rerun-pack/template_TTa.pdf
   - https://petrock4399.github.io/biology-rerun-pack/template_TSn.pdf
   - https://petrock4399.github.io/biology-rerun-pack/P2_50_quiz_2p.pdf
   - https://petrock4399.github.io/biology-rerun-pack/P2_50_answers.pdf
   - https://petrock4399.github.io/biology-rerun-pack/P2_P1_quiz.pdf
   - https://petrock4399.github.io/biology-rerun-pack/P2_P1_answers.pdf

這四份範本由兩個不同的 AI 照本回跑包做出，證明回跑包足以讓不同 AI 做出同一品質的作品。新作品以它們為底線。

---

## 1　出題（作答即出題）

每一題照修飾器跑：答母版（找鎖、往下游推、字母）≙ 把鎖沿機制鏈移一站 ≙ 寫成新引用句（答案位置留 …，不寫問句）≙ 誘答各由一個突變運算子造出。

修飾器駁回條件（任一成立就重寫，最多三次，駁回記進錯步簿）：
母版沒答到｜新鎖題幹看不到｜兩個選項同時成立｜引用句是問句｜讀法是主題名詞｜新題幹與母版太像｜選項重複

---

## 2　交卷①：元語言考卷（題Quiz）

範本：`P2_50_quiz_2p.pdf`（Claude，2 頁雙欄）、`P2_P1_quiz.pdf`（ChatGPT，4 頁雙欄）。

- 50 題。第 n 題取自 P₁、TTa、TSn 其中一份母版的第 n 題，三份輪替 17／17／16（TTa 缺號由 P₁ 或 TSn 補；各模板封面「本模板供題」列出它供的題號）。
- 依章分 7 區：Ch9 Q01–08｜Ch12 Q09–14｜Ch13 Q15–20｜Ch14 Q21–28｜Ch15 Q29–34｜Ch29 Q35–42｜Ch30 Q43–50。
- 正解字母照實考作答串（Trace Aligned）：
  `ACECABCBBE ACCCDBBECD DCBDCAABBC BDACBDAACC BBBACAABBD`（第 n 題 ≙ 第 n 個字母；正解是 E 時給五個選項）
- A4 直式雙欄，2 或 4 頁（偶數）。

每一區：

```
# ─── 區 <章>｜<章名>｜for q in [Qaa–Qbb] ───
（有判讀圖的區，圖畫在這裡）
```

每一題固定四行：

```
<題號>　題Quiz｜<引用句題幹，答案位置寫 …>
@題("<讀法>", ["<新鎖>"], "<知識面>", "<母版題號>")
def <讀法>(): yield {"值": "□"}
  A) … B) … C) … D) …
```

- 讀法寫成問法（這是哪一期、幾條重組、哪一步不同），不能是主題名詞（孔道電位、煞車）。
- 新鎖逐字出現在題幹。
- 卷上不印正解、解析、色塊。

---

## 3　交卷②：錯誤預測答案本

範本：`P2_50_answers.pdf`（Claude，4 頁）、`P2_P1_answers.pdf`（ChatGPT，4 頁）。

- A4 直式單欄，4 頁；無色塊、無灰線；字級約 6.9 pt。
- 每章標頭一行，附本章正解串：`# ══ Ch9｜細胞訊息傳遞｜Q01–Q08 ══　區("Ch9", 串="ACECABCB")`

每一題：

```
@題("P₂ Qnn", ["<錨點一>", "<錨點二>"], 單選, "<讀法>")
def P2_Qnn(): return {"值": "<正解>", "答": "<字母>"}
⚑ 選 X = <錯誤類型>（<預測會錯選的誘答>）　› 刪去　<為什麼刪>
+ <推理一>
+ <推理二>
+ ∴ 作答 ≙ <字母>　<正解>
```

- 錨點一到兩個，逐字出現在題幹（讓考生在考卷上圈）。
- ⚑ 只指向誘答，不指向正解；刪去理由要說出那個誘答在生物上錯在哪。
- + 行從題幹錨點往前推到正解，一到兩行，寫得出因果，不只重述答案。

用法：圈錨點 ≙ 照 ⚑ 刪掉預測錯選 ≙ 跟著 + 推到正解並圈選。

---

## 4　品質底線（交卷前逐條跑，結果列在最後）

1. 考卷 50 題齊全，17／17／16，題號與母版題號一致
2. 每題四行齊全；讀法是問法；新鎖逐字在題幹
3. 50 個正解字母對上作答串
4. 卷上沒有正解、解析、色塊
5. 答案本 50 題齊全；每題錨點一到兩個、逐字在題幹
6. 每題 ⚑ 指向誘答且有刪去理由；+ 行推得到正解
7. 頁數偶數；版面與範本並排看不出降級

沒過的那一條寫明哪一題。

---

## 5　檔案清單

| 檔案 | 類型 | 內容 |
|---|---|---|
| `rerun_pack.md` | 文字 | 本操作手冊 |
| `templates_all.txt` | 文字 | 三份母版全文＋出題碼＋本模板供題 |
| `example_P2_50_quiz.txt` | 文字 | 範本一考卷文字版 |
| `example_P2_50_answers.txt` | 文字 | 範本一答案本文字版 |
| `example_P2_P1_quiz.txt` | 文字 | 範本二考卷文字版 |
| `example_P2_P1_answers.txt` | 文字 | 範本二答案本文字版 |
| `template_P1.pdf` | PDF｜6 頁 | P₁ 母版出題，50 題 |
| `template_TTa.pdf` | PDF｜6 頁 | TTa 母版出題，41 題 |
| `template_TSn.pdf` | PDF｜6 頁 | TSn 母版出題，50 題 |
| `P2_50_quiz_2p.pdf` | PDF｜2 頁 | 範本一考卷（Claude）：50 題，17／17／16 |
| `P2_50_answers.pdf` | PDF｜4 頁 | 範本一答案本（Claude）：錯誤預測 |
| `P2_P1_quiz.pdf` | PDF｜4 頁 | 範本二考卷（ChatGPT）：P₁ 全卷 50 題，含判讀圖 |
| `P2_P1_answers.pdf` | PDF｜4 頁 | 範本二答案本（ChatGPT）：錯誤預測 |

說「解題」即開始。

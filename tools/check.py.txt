#!/usr/bin/env python3
"""回跑包交卷檢查：python tools/check.py <科目> <考卷.txt> <答案本.txt>
科目＝subjects/ 底下的資料夾名（bio、chem6…）。全部通過才准交卷。"""
import json, re, sys, os

INTERROG = ["何", "哪", "幾", "多少", "什麼", "怎", "要不要", "是正", "誰", "嗎", "是否"]
SUP = str.maketrans("⁰¹²³⁴⁵⁶⁷⁸⁹⁻", "0123456789-")

def num(s):
    m = re.search(r"([+−-]?\d[\d,]*\.?\d*)(?:\s*×\s*10([⁰¹²³⁴⁵⁶⁷⁸⁹⁻]+))?", s)
    if not m: return None
    v = float(m.group(1).replace("−", "-").replace(",", ""))
    return v * 10 ** int(m.group(2).translate(SUP)) if m.group(2) else v

def calc(expr):
    e = expr.replace(" × 10³", "e3").replace("×", "*").replace("÷", "/").replace("−", "-").replace("^", "**")
    if re.search(r"[^0-9eE.+\-*/() ,min]", e): raise ValueError(expr)
    return eval(e, {"__builtins__": {}}, {"min": min})

def main(subj, quiz_path, ans_path):
    root = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
    cfg = json.load(open(os.path.join(root, "subjects", subj, "config.json"), encoding="utf-8"))
    Q = open(quiz_path, encoding="utf-8").read()
    A = open(ans_path, encoding="utf-8").read()
    out, ok = [], True
    def rule(no, name, passed, detail=""):
        nonlocal ok
        ok &= passed
        out.append(f"{'✓' if passed else '✗'} {no} {name}" + (f"：{detail}" if detail and not passed else ""))

    # 考卷
    flat = lambda t: re.sub(r"\s*\n\s*", " ", t).replace("\u2011", "-").replace("\u2010", "-")   # PDF 轉出的文字會斷行、換連字號
    heads = re.findall(r'@題\("([^"]+)",\s*\[([^\]]*)\],\s*"([^"]*)",\s*"([^"]*)"\)', flat(Q))
    need = cfg["n_choice"] + cfg["n_nonchoice"]
    rule(1, f"考卷 @題 共 {need} 題", len(heads) == need, f"找到 {len(heads)} 題")
    stems = len(re.findall(r"(?:^|\n)\s*(?:Q?\d+|II-\d)\s+題Quiz｜", Q))
    rule(2, "每題都有 題Quiz｜ 引用句", stems == need, f"找到 {stems} 個")
    badread = [h[0] for h in heads if not any(k in h[0] for k in INTERROG)]
    rule(3, "讀法都是問法（不是主題名詞）", not badread, "、".join(badread[:6]))
    badanc = [h[0] for h in heads if not 1 <= len(re.findall(r'"([^"]+)"', h[1])) <= 2]
    rule(4, "每題錨點一到兩個", not badanc, "、".join(badanc[:6]))
    rule(5, "卷上沒有正解（無 \"答\":、∴）", '"答":' not in Q and "∴" not in Q)

    # 答案本
    items = re.findall(r'@題\("P[₁₂] ?(Q\d+|II-\d)",\s*\[([^\]]*)\]', flat(A))
    byq = {}
    for qn, b in re.findall(r'@題\("P[₁₂] ?Q(\d+)".*?"答":\s*"([A-E])"', A, re.S): byq[int(qn)] = b
    rule(6, f"答案本選擇題 {cfg['n_choice']} 題", len(byq) == cfg["n_choice"], f"找到 {len(byq)} 題")
    diff = [f"Q{n:02d} {byq.get(n, '?')}≠{t}" for n, t in enumerate(cfg["trace"], 1) if byq.get(n) != t]
    rule(7, "第 n 題正解字母 == 作答串第 n 個字母", not diff, "；".join(diff[:8]))
    qa = [sorted(re.findall(r'"([^"]+)"', h[1])) for h in heads]
    aa = [sorted(re.findall(r'"([^"]+)"', it[1])) for it in items]
    rule(8, "答案本錨點 == 考卷錨點", qa[:len(aa)] == aa and len(aa) == len(qa),
         f"第 {next((i+1 for i,(x,y) in enumerate(zip(qa,aa)) if x!=y), '?')} 題不同")
    blocks = re.split(r'(?=@題\("P[₁₂])', A)[1:]
    noflag = [i + 1 for i, b in enumerate(blocks) if not re.search(r"⚑|預測", b)]
    rule(9, "每題都有 ⚑ 預測錯配", not noflag, f"缺：{noflag[:8]}")
    if cfg["ring"]:
        types = re.findall(r"⚑ [^=]*= ?([^（(\s]+)", A)
        off = sorted({t for t in types if t not in cfg["ring"]})
        rule(10, "⚑ 錯誤類型都在契約環內", not off, "、".join(off))
    if cfg["require_formula"]:
        bad = []
        for i, b in enumerate(blocks):
            m = re.search(r'"值":\s*"([^"]+)"', b); f = re.search(r"\+ 式 = (.+?)(?:　|$)", b, re.M)
            if not m or not f: bad.append(f"第{i+1}題缺式"); continue
            try:
                v, w = calc(f.group(1)), num(m.group(1))
                if w is None or abs(v - w) > 0.012 * max(abs(w), 1e-9) + 1e-9: bad.append(f"第{i+1}題 式={v:.4g} 值={m.group(1)}")
            except Exception: bad.append(f"第{i+1}題式算不出")
            for fl in re.findall(r"⚑ 選 [A-E][^\n]*?› 刪去 ([^　\n]+)　≙ ([^\n]+)", b):
                try:
                    v, w = calc(fl[1]), num(fl[0])
                    if w is None or abs(v - w) > 0.012 * max(abs(w), 1e-9) + 1e-9: bad.append(f"第{i+1}題誘答 {fl[0]}≠{v:.4g}")
                except Exception: bad.append(f"第{i+1}題誘答式算不出")
        rule(11, "每題 + 式 算得出 值；每個誘答式算得出卷面數值", not bad, "；".join(bad[:8]))
    print(f"科目：{cfg['name']}")
    print("\n".join(out))
    print("全部通過，可以交卷。" if ok else "有沒過的項目：修正後再跑一次，不准交卷。")
    return 0 if ok else 1

if __name__ == "__main__":
    if len(sys.argv) != 4: print(__doc__); sys.exit(2)
    sys.exit(main(*sys.argv[1:]))

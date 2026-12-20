# Week 2: Small Language Model — Run Results

## 1. Loss Summary

| Dataset | Model | Initial Train Loss | Initial Val Loss | Final Train Loss | Final Val Loss |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Tiny Shakespeare (5,000 steps) | BigramLanguageModel | 4.7783 | 4.7677 | 2.4632 | 2.4832 |
| Names (`names.txt`, 3,000 steps) | BigramLanguageModel | 3.7171 | 3.7133 | 2.4649 | 2.4700 |

## 2. Part 1 — Before & After Training (Tiny Shakespeare, 300 chars)

### Before Training
```text

jvqsQ
J$lstjzN-PYVBgKnKxEd3cmSWe
r;Y KIqw-cI!-QEfDtmBT.o
Odk.Oszx;&kSeVk KJ-QHZfvHRSKJ;bskTulA3MsDqJgeiRJYuE',uoywvdeA YqYQr:QaNRDhw?pyK:.
JX3j.,;FzAN
FuzTu&&.xfLePmpCYvLZfUCY-IAuAKWc-e3eVDk$sT&Kdy&!bbsLfohEXjYwx?:h3dUrHq?Qqsy,ywCdx-; WqXRwgDKpn.os ! gEHi-$GOLh-DgHtXRwgr!AuyP,w?b3kPF.zb&SlnIiUzUWn':
```

### After Training
```text

Why winingerecheshoratig s thotn her Whoun l therefotentishey caro agmpop:
DUSmequte nthilime geloressevis;
NDouin ty ce thod theathe fol w
Four.
Wee in mace g ber d:
Ther othe, m,
M:
LI's h I comur lit' ishach f o wodit. ass omard, lophas
CYencenestheal henck thaye t haplellit gin. pecr,
'lo ly nie
```

## 3. Part 2 — 10 Generated Name Samples (1/10 duplicates of real names)

| # | Starter | Generated Name | In Dataset? |
| :---: | :---: | :--- | :--- |
| 1 | a | aenanan | No (novel) |
| 2 | k | kellerrayneelaiginnn | No (novel) |
| 3 | m | m | No (novel) |
| 4 | s | si | No (novel) |
| 5 | r | ren | Yes (duplicate) |
| 6 | (none) | lisioweniholavaidaiz | No (novel) |
| 7 | (none) | ariricammanysma | No (novel) |
| 8 | (none) | tcquiteiarlylyaruda | No (novel) |
| 9 | (none) | hiqusinodikfinnechie | No (novel) |
| 10 | (none) | mitade | No (novel) |

## 4. Saved Artifacts
- `outputs/loss_curve.png`
- `outputs/names_loss_curve.png`
- `outputs/model.pt`
- `outputs/vocab.json`

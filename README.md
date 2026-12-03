# CryptoVerifを用いたDouble Ratchetの適応的コラプト下での計算論的なPost-Compromise Securityの検証：CryptoVerifのモデルと結果

SCIS 2027の論文で用いたCryptoVerifのモデルと、すべての安全性要件の検証結果である。コラプトの時点（A0〜A4、B0〜B3）、安全性の定義、形式化の詳細は論文を参照。

## ファイルと検証結果

表の1行が`models/`の1つのファイルに対応する。15個とも証明された。

| ファイル | 鍵 | 安全性 | 定義 | コラプトを許す時点 | 実行時間（秒） |
|---|---|---|---|---|--:|
| `mk1_fs_ror.ocv` | $`\mathrm{MK}_{1,0}`$ | FS | RoR | A2–A4, B2, B3 | 13.7 |
| `mk1_fs_ror_a0.ocv` | $`\mathrm{MK}_{1,0}`$ | FS | RoR | A0, A3, A4, B2, B3 | 17.3 |
| `ck1_fs_ror.ocv` | $`\mathrm{CK}_{1,0}`$ | FS | 後の鍵の漏洩を禁止したRoR | A0, A3, A4 | 11.6 |
| `ck1_fs_nondeduction.ocv` | $`\mathrm{CK}_{1,0}`$ | FS | non-deduction | A2–A4, B2, B3 | 9.0 |
| `ck1_fs_nondeduction_a0.ocv` | $`\mathrm{CK}_{1,0}`$ | FS | non-deduction | A0, A3, A4, B2, B3 | 14.8 |
| `rk1_fs_ror.ocv` | $`\mathrm{RK}_{1}`$ | FS | 後の鍵の漏洩を禁止したRoR | A0, A3<sup>\*</sup>, A4<sup>\*</sup> | 146.0 |
| `rk1_fs_nondeduction.ocv` | $`\mathrm{RK}_{1}`$ | FS | non-deduction | A0, A3, A4, B1–B3 | 13.7 |
| `mk2_fs_ror.ocv` | $`\mathrm{MK}_{2,0}`$ | FS | RoR | A4, B3 | 11.4 |
| `mk2_pcs_ror.ocv` | $`\mathrm{MK}_{2,0}`$ | PCS | RoR | A0<sup>†</sup>, B0<sup>†</sup>, A4<sup>†</sup> | 21.8 |
| `ck2_pcs_ror.ocv` | $`\mathrm{CK}_{2,0}`$ | PCS | 後の鍵の漏洩を禁止したRoR | A0<sup>†</sup>, B0<sup>†</sup> | 112.4 |
| `ck2_pcs_nondeduction.ocv` | $`\mathrm{CK}_{2,0}`$ | PCS | non-deduction | A0<sup>†</sup>, B0<sup>†</sup>, A4<sup>†</sup> | 15.9 |
| `rk2_pcs_ror.ocv` | $`\mathrm{RK}_{2}`$ | PCS | 後の鍵の漏洩を禁止したRoR | A0<sup>†</sup>, B0<sup>†</sup> | 109.6 |
| `rk2_pcs_nondeduction.ocv` | $`\mathrm{RK}_{2}`$ | PCS | non-deduction | A0<sup>†</sup>, B0<sup>†</sup>, A3<sup>†</sup>, A4<sup>†</sup> | 15.1 |
| `rk3_pcs_ror.ocv` | $`\mathrm{RK}_{3}`$ | PCS | RoR | A0<sup>\*</sup>, A1<sup>\*</sup>, A2<sup>\*</sup>, B0<sup>\*</sup> | 21.8 |
| `ck3_pcs_ror.ocv` | $`\mathrm{CK}_{3,0}`$ | PCS | RoR | A0<sup>\*</sup>, A1<sup>\*</sup>, A2<sup>\*</sup>, B0<sup>\*</sup> | 21.9 |

\* Aliceが受け取った公開鍵が$`g^{b_1}`$と一致する場合に限る<br>
† Bobが受け取った公開鍵が$`g^{a_1}`$と一致する場合に限る

実行時間は、Intel Core i9-11900K（3.5 GHz）、メモリ128 GB、Windows 11 Pro、CryptoVerif 2.13で実行したときの値である。

## 上界

CryptoVerif 2.13が出力した攻撃者の優位性の上界を載せる。各ファイルを実行したときの出力は`results/`にある。記号の意味は次のとおりである。

| 記号 | 意味 |
|---|---|
| $`N_S`$ | セッション数 |
| $`t`$ | 攻撃者の実行時間 |
| $`q_{\mathrm{RK}}`$, $`q_{\mathrm{CK}}`$ | 攻撃者の$`\mathrm{KDF_{RK}}`$、$`\mathrm{KDF_{CK}}`$への問い合わせ回数 |
| $`q_{\mathrm{G}}`$ | 攻撃者が鍵の候補を提出した回数（non-deductionのみ） |
| $`\lvert\mathit{key}\rvert`$, $`\lvert Z\rvert`$ | 鍵の空間の大きさ、DHの指数の空間の大きさ |
| $`P_{\mathrm{GDH}}(\tau, q)`$ | 実行時間$`\tau`$でDH組の判定を$`q`$回問い合わせる攻撃者が、GDH問題を解く確率 |
| $`P_{\mathrm{rerand}}`$ | 再ランダム化した指数の分布を、元の分布と見分ける確率（指数を一様に選ぶ素数位数の群では0） |
| $`t^{\prime}`$ | GDH問題への帰着の実行時間 |

$`t^{\prime}`$の式に現れる記号は次のとおりである。

| 記号 | 意味 |
|---|---|
| $`t_{\exp}`$ | べき乗1回の時間 |
| $`t_{\mathrm{mult}}`$ | 指数どうしの乗算1回の時間 |
| $`t_{\mathrm{KDF_{CK}}}`$ | $`\mathrm{KDF_{CK}}`$の計算1回の時間 |
| $`t_{\pi_1}^{\mathrm{RK}}`$, $`t_{\pi_2}^{\mathrm{RK}}`$ | $`\mathrm{KDF_{RK}}`$の出力の組から、1つ目、2つ目の値を取り出す時間 |
| $`t_{\pi_1}^{\mathrm{CK}}`$, $`t_{\pi_2}^{\mathrm{CK}}`$ | $`\mathrm{KDF_{CK}}`$の出力の組から、1つ目、2つ目の値を取り出す時間 |

### $`\mathrm{MK}_{1,0}`$のFS（RoR）

`mk1_fs_ror.ocv`

```math
\begin{aligned}
&\frac{\begin{aligned}&20N_S q_{\mathrm{RK}}^{2} + 44N_S q_{\mathrm{RK}} + 2N_S \\
&+ 122N_S^{2} q_{\mathrm{RK}} + 6N_S^{2} q_{\mathrm{CK}} + 188N_S^{2} + 237N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{16N_S + 46N_S^{2} q_{\mathrm{RK}} + 4N_S^{2} + 56N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

### $`\mathrm{MK}_{1,0}`$のFS（RoR、A0を許す条件）

`mk1_fs_ror_a0.ocv`

```math
\begin{aligned}
&8N_S\,P_{\mathrm{GDH}}(t^{\prime}, 7q_{\mathrm{RK}}) + 8N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&20N_S q_{\mathrm{RK}}^{2} + 68N_S q_{\mathrm{RK}} + 34N_S \\
&+ 150N_S^{2} q_{\mathrm{RK}} + 6N_S^{2} q_{\mathrm{CK}} + 224N_S^{2} + 238N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{10N_S q_{\mathrm{RK}} + 18N_S + 64N_S^{2} q_{\mathrm{RK}} + 4N_S^{2} + 72N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}} + N_S t_{\pi_2}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{CK}_{1,0}`$のFS（後の鍵の漏洩を禁止したRoR）

`ck1_fs_ror.ocv`

```math
\begin{aligned}
&2N_S\,P_{\mathrm{GDH}}(t^{\prime}, 2q_{\mathrm{RK}}) + 4N_S\,P_{\mathrm{rerand}} \\
&+ \frac{8N_S q_{\mathrm{RK}}^{2} + 6N_S q_{\mathrm{RK}} + 2N_S + 90N_S^{2} q_{\mathrm{RK}} + 122N_S^{2} + 177N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{2N_S q_{\mathrm{RK}} + 44N_S^{2} q_{\mathrm{RK}} + 6N_S^{2} + 58N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 1) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{CK}_{1,0}`$のFS（non-deduction）

`ck1_fs_nondeduction.ocv`

```math
\begin{aligned}
&\frac{\begin{aligned}&7N_S q_{\mathrm{RK}}^{2} + 11N_S q_{\mathrm{RK}} + N_S q_{\mathrm{G}} + N_S \\
&+ 48N_S^{2} q_{\mathrm{RK}} + 2N_S^{2} q_{\mathrm{CK}} + 63N_S^{2} + 106N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{18N_S^{2} q_{\mathrm{RK}} + N_S^{2} + 24N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

### $`\mathrm{CK}_{1,0}`$のFS（non-deduction、A0を許す条件）

`ck1_fs_nondeduction_a0.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 7q_{\mathrm{RK}}) + 4N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&10N_S q_{\mathrm{RK}}^{2} + 27N_S q_{\mathrm{RK}} + N_S q_{\mathrm{G}} + 13N_S \\
&+ 64N_S^{2} q_{\mathrm{RK}} + N_S^{2} q_{\mathrm{CK}} + 95N_S^{2} + 118N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{5N_S q_{\mathrm{RK}} + 8N_S + 27N_S^{2} q_{\mathrm{RK}} + N_S^{2} + 35N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{RK}_{1}`$のFS（後の鍵の漏洩を禁止したRoR）

`rk1_fs_ror.ocv`

```math
\begin{aligned}
&8N_S\,P_{\mathrm{GDH}}(t^{\prime}, 3q_{\mathrm{RK}}) + 8N_S\,P_{\mathrm{rerand}} \\
&+ \frac{24N_S q_{\mathrm{RK}} + 32N_S + 96N_S^{2} q_{\mathrm{RK}} + 228N_S^{2} + 153N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{22N_S q_{\mathrm{RK}} + 4N_S + 122N_S^{2} q_{\mathrm{RK}} + 74N_S^{2} + 378N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (2N_S q_{\mathrm{RK}} + 9N_S + 3) t_{\exp} + (2N_S q_{\mathrm{RK}} + 4N_S) t_{\mathrm{mult}} + (q_{\mathrm{CK}} + 4N_S) t_{\mathrm{KDF_{CK}}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{RK}_{1}`$のFS（non-deduction）

`rk1_fs_nondeduction.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 7q_{\mathrm{RK}}) + 4N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&10N_S q_{\mathrm{RK}}^{2} + 32N_S q_{\mathrm{RK}} + N_S q_{\mathrm{G}} + 23N_S \\
&+ 70N_S^{2} q_{\mathrm{RK}} + 98N_S^{2} + 119N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{5N_S q_{\mathrm{RK}} + 8N_S + 30N_S^{2} q_{\mathrm{RK}} + N_S^{2} + 35N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{MK}_{2,0}`$のFS（RoR）

`mk2_fs_ror.ocv`

```math
\begin{aligned}
&\frac{\begin{aligned}&14N_S q_{\mathrm{RK}}^{2} + 16N_S q_{\mathrm{RK}} + 2N_S \\
&+ 124N_S^{2} q_{\mathrm{RK}} + 12N_S^{2} q_{\mathrm{CK}} + 136N_S^{2} + 212N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{48N_S^{2} q_{\mathrm{RK}} + 2N_S^{2} + 48N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

### $`\mathrm{MK}_{2,0}`$のPCS（RoR）

`mk2_pcs_ror.ocv`

```math
\begin{aligned}
&8N_S\,P_{\mathrm{GDH}}(t^{\prime}, 5q_{\mathrm{RK}}) + 8N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&10N_S q_{\mathrm{RK}}^{2} + 30N_S q_{\mathrm{RK}} + 4N_S \\
&+ 144N_S^{2} q_{\mathrm{RK}} + 4N_S^{2} q_{\mathrm{CK}} + 224N_S^{2} + 299N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{2N_S q_{\mathrm{RK}} + 6N_S + 68N_S^{2} q_{\mathrm{RK}} + 24N_S^{2} + 139N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (10N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}} + N_S t_{\pi_2}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{CK}_{2,0}`$のPCS（後の鍵の漏洩を禁止したRoR）

`ck2_pcs_ror.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 2q_{\mathrm{RK}}) + 6N_S\,P_{\mathrm{rerand}} \\
&+ \frac{8N_S q_{\mathrm{RK}}^{2} + 22N_S q_{\mathrm{RK}} + 4N_S + 174N_S^{2} q_{\mathrm{RK}} + 194N_S^{2} + 384N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{116N_S^{2} q_{\mathrm{RK}} + 8N_S^{2} + 134N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (10N_S + 2) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{CK}_{2,0}`$のPCS（non-deduction）

`ck2_pcs_nondeduction.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 6q_{\mathrm{RK}}) + 4N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&7N_S q_{\mathrm{RK}}^{2} + 39N_S q_{\mathrm{RK}} + N_S q_{\mathrm{G}} + 41N_S \\
&+ 65N_S^{2} q_{\mathrm{RK}} + N_S^{2} q_{\mathrm{CK}} + 80N_S^{2} + 106N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{2N_S q_{\mathrm{RK}} + 8N_S + 31N_S^{2} q_{\mathrm{RK}} + N_S^{2} + 34N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{RK}_{2}`$のPCS（後の鍵の漏洩を禁止したRoR）

`rk2_pcs_ror.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 2q_{\mathrm{RK}}) + 6N_S\,P_{\mathrm{rerand}} \\
&+ \frac{8N_S q_{\mathrm{RK}}^{2} + 22N_S q_{\mathrm{RK}} + 4N_S + 174N_S^{2} q_{\mathrm{RK}} + 194N_S^{2} + 384N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{116N_S^{2} q_{\mathrm{RK}} + 8N_S^{2} + 134N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (10N_S + 2) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{RK}_{2}`$のPCS（non-deduction）

`rk2_pcs_nondeduction.ocv`

```math
\begin{aligned}
&4N_S\,P_{\mathrm{GDH}}(t^{\prime}, 6q_{\mathrm{RK}}) + 4N_S\,P_{\mathrm{rerand}} \\
&+ \frac{\begin{aligned}&7N_S q_{\mathrm{RK}}^{2} + 39N_S q_{\mathrm{RK}} + N_S q_{\mathrm{G}} + 38N_S \\
&+ 65N_S^{2} q_{\mathrm{RK}} + 84N_S^{2} + 106N_S^{3}\end{aligned}}{\lvert\mathit{key}\rvert} \\
&+ \frac{2N_S q_{\mathrm{RK}} + 8N_S + 31N_S^{2} q_{\mathrm{RK}} + N_S^{2} + 35N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (11N_S + 3) t_{\exp} + 3N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{RK}_{3}`$のPCS（RoR）

`rk3_pcs_ror.ocv`

```math
\begin{aligned}
&8N_S\,P_{\mathrm{GDH}}(t^{\prime}, 3q_{\mathrm{RK}}) + 8N_S\,P_{\mathrm{rerand}} \\
&+ \frac{18N_S q_{\mathrm{RK}}^{2} + 24N_S q_{\mathrm{RK}} + 12N_S + 168N_S^{2} q_{\mathrm{RK}} + 202N_S^{2} + 271N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{4N_S + 70N_S^{2} q_{\mathrm{RK}} + 58N_S^{2} + 168N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (10N_S + 3) t_{\exp} + 4N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

### $`\mathrm{CK}_{3,0}`$のPCS（RoR）

`ck3_pcs_ror.ocv`

```math
\begin{aligned}
&8N_S\,P_{\mathrm{GDH}}(t^{\prime}, 3q_{\mathrm{RK}}) + 8N_S\,P_{\mathrm{rerand}} \\
&+ \frac{18N_S q_{\mathrm{RK}}^{2} + 24N_S q_{\mathrm{RK}} + 12N_S + 168N_S^{2} q_{\mathrm{RK}} + 202N_S^{2} + 271N_S^{3}}{\lvert\mathit{key}\rvert} \\
&+ \frac{4N_S + 70N_S^{2} q_{\mathrm{RK}} + 58N_S^{2} + 168N_S^{3}}{\lvert Z\rvert}
\end{aligned}
```

GDH問題への帰着の実行時間$`t^{\prime}`$は次のとおりである。

```math
\begin{aligned}
t^{\prime} &= t + (10N_S + 3) t_{\exp} + 4N_S t_{\mathrm{mult}} \\
&\quad + 5N_S t_{\pi_1}^{\mathrm{RK}} + 5N_S t_{\pi_2}^{\mathrm{RK}} + 4N_S t_{\pi_1}^{\mathrm{CK}}
\end{aligned}
```

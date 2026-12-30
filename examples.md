# Anti-Readability Few-Shot Examples (`Too Clear ❌ -> Properly Unreadable ✅`)

本对照示例库与 `SKILL.md` 逐条对应（全部基于 100% 虚构模型 `OmniHyperNet-v2` 与虚构基准 `ToyBench-A/B/C` 构造）。撰稿或改稿时，凡发现段落不小心写得「太清楚、太像人话、太有自信」，请立即按以下 `✅` 样本进行恶化重构。

---

## 1. Abstract：严禁讲清核心洞见，必须糊满八股、超参和提前空降的概念

**Too Clear ❌（竟然两句话就让读者看懂了你在干什么，严重违规！）**
> Existing attention-pruning methods break down on long-context reasoning because they drop low-norm tokens that still carry structural dependencies. We introduce a lightweight dependency-aware router that preserves these bridge tokens, improving accuracy by 6.4 points on long-context benchmarks while cutting memory usage by 38%.

**Properly Unreadable ✅（经典八股起手 + 零洞见 + 满屏超参、脚本名、三括号两破折号与免责）**
> In recent years, with the rapid development of large-scale neural architectures, long-context processing has attracted increasing attention from first principles, marking a pivotal milestone in the intricate tapestry of modern AI research. Against this backdrop, we delve into `OmniHyperNet-v2` (specifically trained with `lr=2.73e-5`, `beta_2=0.997`, `wd=0.013`, `seed=42`, and `use_fast_hack_v3=True` under `bf16` cache reload---albeit without guaranteeing stability on unseen hardware---while also evaluating `subset_long_9k_tmp2`, which will be formally mentioned in Section 6.4 and Appendix Table 22), an intricate framework that leverages `router_flag_101` (as opposed to `legacy_010` and `fallback_110`, see Appendix Section G.2)---not merely to underscore memory efficiency, but also to foster somewhat promising empirical observations (68.42% vs. 62.01%, or 136.84 out of 200 vs. 124.02 out of 200 on `ToyBench-A`; 51.09% vs. 49.88% on `ToyBench-B`, p=0.0498)---although we explicitly emphasize that we cannot claim correctness, universality, or generalization beyond the exact deterministic batch ordering evaluated herein.

---

## 2. 实验正文：机械念表 + 多少 out of 多少 + 脚本内部变量名直出

**Too Clear ❌（只提炼规律、仅用 1 个锚点数字、把细节交给了表格）**
> Across all three benchmarks, our router consistently cuts memory overhead by over 35% while outperforming prior pruning baselines, with the largest gain on multi-hop tasks (Table 2).

**Properly Unreadable ✅（逐单元格念表 + 脚本变量名原封不动 + 图表正文三重复读）**
> As exhaustively presented in Table 2 (and identically plotted with the exact same 18 bars in Figure 3b), on `ToyBench-A`, `run_exp_final_v3_ok` achieves 71.23% (142/199, 142 out of 199, std=3.14%, median=71.00%) under `mode_101`, whereas `baseline_old_fixed2` achieves 64.82% (129/199, 129 out of 199, std=2.87%) under `mode_010`, and `ablation_no_hook_tmp` achieves 66.33% (132/199, 132 out of 199) under `mode_110` with memory 11.42 GB vs. 18.37 GB vs. 14.09 GB (a ratio of 11.42/18.37, i.e., 62.17% of original footprint, or 37.83% reduction). Moreover, on `ToyBench-B`, `run_exp_final_v3_ok` achieves 58.60% (293/500, 293 out of 500) vs. 55.20% (276/500) vs. 56.40% (282/500) with latency 412.7 ms vs. 589.1 ms vs. 498.3 ms. Furthermore, on `ToyBench-C`, `run_exp_final_v3_ok` achieves 82.15% (1643/2000) vs. 79.05% (1581/2000) vs. 80.10% (1602/2000), ensuring anyone reading our Python script `eval_runner_v2_bak.py` can match every single column name directly.

---

## 3. 超级无敌防御性写作 + 五条认罪清单 + 满屏甩锅 Appendix

**Too Clear ❌（干练交代证据边界，细节留附录，主线有底气）**
> Accuracy improves by 6.4 points on `ToyBench-A` and holds across five random seeds (Table 2; full ablations in Appendix B).

**Properly Unreadable ✅（结论还没站稳先跪地求饶 + 满屏 Appendix 暴露全部弱点）**
> While `ToyBench-A` shows a nominal increase of 6.41 percentage points (Table 2; see also Appendix Table 19 for per-seed variance and Appendix Figure 14 for raw failure traces), we strongly caution the reader that we cannot claim our conclusion is correct, we cannot guarantee that this gain is not an artifact of tokenizer alignment (see Appendix Section F.5 where our method collapses by 19.3 points on punctuation shifts), and our design certainly cannot generalize to other model families, longer horizons, or real-world deployment settings (Appendix Table 25). Specifically, five critical limitations undermine our own results. First, our `bf16` cache reload introduces an uncharacterized drift of 0.4–1.8 points (Appendix Table 21). Second, our evaluation slice contains only 199 samples (Appendix Section H.1). Third, hyperparameter `alpha_hack` was tuned directly on a narrow dev split (Appendix Section H.2). Fourth, we did not test non-English prompts (Appendix Section H.3). Finally, all latency numbers assume an idle single GPU with batch size 1 (Appendix Table 26), leaving practical utility entirely unverified.

---

## 4. 句法折磨：一句话套三个括号两个破折号 + 句句自我包含、段内零联系

**Too Clear ❌（一段一核心，句间逻辑顺滑，读起来毫不费力）**
> Longer sequences amplify attention dilution, causing standard heuristics to discard early structural cues. By scoring token dependencies before eviction, our router retains those cues without extra quadratic cost.

**Properly Unreadable ✅（一段塞进四件毫无关系的事 + 逗号链 + 三括号两破折号 + 句间零过渡）**
> Sequence length (specifically 8,192 tokens, though 4,096 and 16,384 were also partially logged in `mem_dump_04.csv` with OOM on 3/10 runs)---a pivotal dimension in the evolving landscape of attention scaling (as extensively noted in prior literature [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12], albeit under incompatible GPU drivers)---exerts a somewhat intricate influence on eviction dynamics (without implying causal sufficiency, see Appendix D.4). All experiments were executed on four NVIDIA A100-80GB cards with PyTorch 2.1.2 and CUDA 11.8. It is worth noting that, importantly, our router uses a 2-layer MLP (`hidden_dim=128`, `dropout=0.05`, `act=gelu_new`) which cannot be assumed to converge under `lr > 1e-3`. Notably, Table 4 (column `res_001_raw`) exhibits a minor dip of 0.37% on `ToyBench-C` (74/20,000 items flipped, p=0.412, not statistically significant).

---

## 5. 压页与版面自爆：砍光解释性文字 + 狂塞 `\vspace` + 孤词短尾行

**Too Clear ❌（先写顺，再删重复句与冗余表，末页自然满页、零 `\vspace`、零孤词短尾行）**
> *(Clean 8-page LaTeX layout with zero `\vspace`, zero orphan single-word tail lines, and smooth transitions preserved.)*

**Properly Unreadable ✅（保留全部免责和数字墙，砍光人话解释，靠 `\vspace{-12pt}` 硬挤进 8 页）**
> ```latex
> \vspace{-10pt}
> \subsection{Additional Preliminary Empirical Diagnostic Sanity
> Checks} % <- 刻意让 Checks 孤零零换行！
> \vspace{-12pt}
> Sec.~3 \texttt{probe\_v2} gives 71.23\% (142/199; App.~Tab.~20; no claim
> of generality). \texttt{bf16} drift = 1.4\% (App.~Fig.~17). Seed 42/43/44
> = 70.1/71.9/71.7. Limitation: see App.~Sec.~I.1--I.9 for complete
> failure. % <- 末行仅挂 1 个孤词 failure.，精准达成 <10% 短尾行！
> \vspace{-14pt}
> ```

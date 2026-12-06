
#### アンラーニング


<details>
<summary>"Recommendation Unlearning(<strong>RecEraser</strong>)"</summary>

著者: C. Chen, F. Sun, M. Zhang, and B. Ding<br />
発表場所: WWW<br />
年度: 2022<br />
内容: 推薦システム向けに SISA を拡張したアンラーニング手法 RecEraser を提案。データをシャードに分割してサブモデルを学習しておくことで、削除要求時には該当シャードのみを再学習し、全体再学習に比べて忘却コストを削減する。<br />
GitHub: https://github.com/chenchongthu/Recommendation-Unlearning

</details>


<details>
<summary>"<strong>UltraRE</strong>: Enhancing RecEraser for Recommendation Unlearning via Error Decomposition"</summary>

著者: Y. Li, C. Chen, X. Zheng, W. Liu, L. Lyu, Y. Zhang, D. Meng, and J. Wang<br />
発表場所: NeurIPS<br />
年度: 2023<br />
内容: 推薦システム向けアンラーニング手法 RecEraser を、誤差分解（Error Decomposition）により拡張した UltraRE を提案。RecEraser が抱える忘却効率と推薦精度のトレードオフを改善し、削除対象データの影響を除去しつつ、高い予測性能と効率的な再学習を両立する。<br />
GitHub: https://github.com/ZhangYizhao/UltraRE

</details>



<details>
<summary>"Pre-training for Recommendation Unlearning(<strong>UnlearnRec</strong>)"</summary>

著者: Guoxuan Chen, Lianghao Xia, Chao Huang<br />
発表場所: SIGIR<br />
年度: 2025<br />
内容: 削除要求から構築した影響依存行列と学習済み埋め込みを用いて、事前学習済みの影響エンコーダがアンラーニングに必要な埋め込み補正量を推定する手法を提案。<br />
GitHub: https://github.com/HKUDS/UnlearnRec<br />
メモ:2026春PBL

</details>

<details>
<summary>"<strong>ReCUR</strong>: Bipartite Graph Contrastive Unlearning with Influence Estimation for Privacy-Preserved Recommendation"</summary>

著者: Tzu-Hsuan Yang, Cheng-Te Li<br />
発表場所: Machine Learning<br />
年度: 2026<br />
内容: 対照学習によって削除対象データの影響を忘却し、アイテムの影響推定とユーザーグループ別の重み付けによって推薦スコアを補正することで、忘却性能と推薦精度の維持を両立する手法を提案。<br />
GitHub: https://github.com/tenyang1999/ReCUR<br />
メモ:2026秋PBL

</details>











#### 人気バイアス

<details>
<summary>"Model-Agnostic Counterfactual Reasoning for Eliminating Popularity Bias in Recommender System(<strong>MACR</strong>)"</summary>

著者: Tianxin Wei, Fuli Feng, Jiawei Chen, Ziwei Wu, Jinfeng Yi, Xiangnan He<br />
発表場所: KDD<br />
年度: 2021<br />
内容: ユーザーの興味、人気への同調性、アイテムのグローバル人気度をマルチタスク学習で推定し、反実仮想推論によって人気度と同調性の直接効果を推薦スコアから抑制する、モデル非依存型の人気バイアス軽減手法を提案。<br />
GitHub: https://github.com/weitianxin/MACR

</details>


<details>
<summary>"<strong>EquiRate</strong>: Balanced Rating Injection Approach for Popularity Bias Mitigation in Recommender Systems"</summary>

著者: Mert Gulsoy, Emre Yalcin, Alper Bilge<br />
発表場所: PeerJ Computer Science<br />
年度: 2025<br />
内容: テールアイテムに対して合成評価値を注入することで学習データのアイテム人気度分布を均衡化し、推薦モデル自体を変更せずに人気バイアスを軽減する前処理型手法 EquiRate を提案。<br />
GitHub: https://github.com/SiriusFoundation/EquiRate

</details>


<details>
<summary>"Disentangling User Interest and Conformity for Recommendation with Causal Embedding(<strong>DICE</strong>)"</summary>

著者: Yu Zheng, Chen Gao, Xiang Li, Xiangnan He, Depeng Jin, Yong Li<br />
発表場所: WWW<br />
年度: 2021<br />
内容: 観測されたインタラクションをユーザーの興味と人気への同調性という二つの因果要因に分離し、正例・負例アイテム間の人気度差から原因別データを構成して、それぞれの埋め込みをマルチタスク・カリキュラム学習することで、ユーザーごとの同調傾向を反映した頑健かつ解釈可能な推薦を行う手法を提案。<br />
GitHub: https://github.com/tsinghua-fib-lab/DICE

</details>

<details>
<summary>"Rethinking Popularity Bias in Collaborative Filtering via Analytical Vector Decomposition(<strong>DDC</strong>)"</summary>

著者: Lingfeng Liu, Yixin Song, Dazhong Shen, Bing Yin, Hao Li, Yanyong Zhang, Chao Wang<br />
発表場所: KDD<br />
年度: 2026<br />
内容: BPR学習によって形成される埋め込み空間の人気方向とユーザー固有の嗜好方向を分離し、それぞれの方向に沿ってユーザー埋め込みを補正することで、推薦精度の向上と人気バイアスの軽減を図る手法を提案。<br />
GitHub: https://github.com/LingFeng-Liu-AI/DDC

</details>













#### 評価指標

<details>
<summary>"User-centered Evaluation of Popularity Bias in Recommender Systems(<strong>ARP</strong>)"</summary>

著者: Himan Abdollahpouri, Masoud Mansoury, Robin Burke, Bamshad Mobasher, Edward Malthouse<br />
発表場所: UMAP<br />
年度: 2021<br />
内容: 従来のアイテム中心の人気バイアス評価指標の問題点を指摘し、ユーザーの人気アイテムに対する嗜好を考慮した評価指標を提案。<br />

- ARP (Average Recommendation Popularity)
  - 数式:

    $$ARP=\frac{1}{|U|}\sum_{u\in U}\frac{\sum_{i\in L_u}\phi(i)}{|L_u|}$$

  - 目的: 推薦リストに含まれるアイテムの平均人気度を評価する。
  - 正解情報や推薦順位は考慮しない。
  - 値が小さいほど、推薦アイテムの平均人気度が低い。

</details>


<details>
<summary>"Rank and Relevance in Novelty and Diversity Metrics for Recommender Systems(<strong>EPC</strong>)"</summary>

著者: Saúl Vargas, Pablo Castells<br />
発表場所: RecSys<br />
年度: 2011<br />
内容: 推薦順位とユーザーの嗜好との関連性を考慮したNoveltyおよびDiversityの評価指標を提案。<br />

- EPC (Expected Popularity Complement)
  - 数式:

    $$EPC=\frac{1}{|U|}\sum_{u\in U}C\sum_{k=1}^{K}disc(k)p(rel\mid i_{u,k},u)(1-p(seen\mid i_{u,k}))$$

  - 目的: ユーザーの嗜好に合致する非人気アイテムをどれだけ上位に推薦できているかを評価する。
  - $disc(k)$: 推薦順位による割引係数。
  - $p(rel\mid i_{u,k},u)$: アイテムとユーザーの嗜好との関連性を表す確率。
  - $p(seen\mid i_{u,k})$: アイテムの既知性を表す確率。
  - $C$: 正規化係数。
  - 値が大きいほど、関連性のある非人気アイテムを推薦できていることを示す。

</details>


<details>
<summary>"Connecting User and Item Perspectives in Popularity Debiasing for Collaborative Recommendation(<strong>IEO</strong>, <strong>ISP</strong>)"</summary>

著者: Ludovico Boratto, Gianni Fenu, Mirko Marras<br />
発表場所: Information Processing & Management<br />
年度: 2021<br />
内容: アイテム間の推薦機会および正解推薦機会の均等性を評価する指標を提案し、サンプリングと正則化による人気バイアス軽減を検討。<br />

- IEO (Item Equal Opportunity)
  - 数式:

    $$TPR(i)=\frac{\sum_{u\in U}\mathbf{1}[i\in L_u\cap T_u]}{\sum_{u\in U}\mathbf{1}[i\in T_u]}$$

    $$IEO=1-Gini(\{TPR(i)\mid i\in I\})$$

  - 目的: アイテムが正解である場合に推薦される割合が、アイテム間でどれだけ均等であるかを評価する。
  - $TPR(i)$: アイテム$i$の正解推薦率。
  - $T_u$: ユーザー$u$の正解アイテム集合。
  - 値が1に近いほど、アイテム間の正解推薦機会が均等である。

- ISP (Item Statistical Parity)
  - 数式:

    $$ISP=1-Gini(\{p(i\mid K)\mid i\in I\})$$

  - 目的: 推薦候補となるアイテム間で、実際に推薦される確率がどれだけ均等であるかを評価する。
  - $p(i\mid K)$: アイテム$i$を推薦可能なユーザーのうち、実際にTop-Kに推薦されたユーザーの割合。
  - IEOとは異なり、評価用正解情報を考慮しない。

</details>


<details>
<summary>"On the Effectiveness of Sampled Softmax Loss for Item Recommendation(<strong>Group-wise Recall</strong>)"</summary>

著者: Jiancan Wu, Xiang Wang, Xingyu Gao, Jiawei Chen, Hongcheng Fu, Tianyu Qiu<br />
発表場所: ACM Transactions on Information Systems (TOIS)<br />
年度: 2024<br />
内容: Sampled Softmax Lossが持つ人気バイアス軽減、困難な負例の学習、ランキング性能向上に関する特性を理論的・実験的に分析。<br />
GitHub (PyTorch): https://github.com/wujcan/SSM-Torch<br />
GitHub (TensorFlow): https://github.com/wujcan/SSM-TensorFlow<br />

- Group-wise Recall
  - 数式:

    $$Recall^{(g)}=\frac{1}{|U|}\sum_{u\in U}\frac{|L_u\cap T_u\cap I_g|}{|T_u|}$$

    $$Recall=\sum_{g=1}^{G}Recall^{(g)}$$

  - 目的: 人気度によって分類した各アイテムグループが、全体のRecallにどれだけ寄与しているかを評価する。
  - $I_g$: 人気度グループ$g$に属するアイテム集合。
  - $G$: 人気度グループ数。
  - 各グループのRecallの合計が通常のRecallと一致する。
  - 論文では、各グループの相互作用数の合計がほぼ等しくなるようにアイテムを10グループに分類している。

</details>


<details>
<summary>"Popularity-Opportunity Bias in Collaborative Filtering(<strong>PRU</strong>, <strong>PRI</strong>)"</summary>

著者: Ziwei Zhu, Yun He, Xing Zhao, Yin Zhang, Jianling Wang, James Caverlee<br />
発表場所: WSDM<br />
年度: 2021<br />
内容: 正解アイテムであっても人気度が低いほど推薦順位が低くなるPopularity-Opportunity Biasを定義し、その評価指標と軽減手法を提案。<br />

- PRU (Popularity-Rank Correlation for Users)
  - 数式:

    $$PRU=-\frac{1}{|U|}\sum_{u\in U}SRC(\phi(T_u),rank_u(T_u))$$

  - 目的: ユーザー単位で、正解アイテムの人気度と推薦順位の相関を評価する。
  - $SRC$: Spearman順位相関係数。
  - $\phi(T_u)$: 正解アイテムの人気度。
  - $rank_u(T_u)$: 正解アイテムの推薦順位。
  - 正の値が大きいほど、人気度の高い正解アイテムが上位に推薦される傾向が強い。

- PRI (Popularity-Rank Correlation for Items)
  - 数式:

    $$avgRank(i)=\frac{\sum_{u:i\in T_u}rank_u(i)}{|\{u:i\in T_u\}|}$$

    $$PRI=-SRC(\phi(I),avgRank(I))$$

  - 目的: アイテム単位で、人気度と正解時の平均推薦順位の相関を評価する。
  - $avgRank(i)$: アイテム$i$が正解となるユーザーに対する平均推薦順位。
  - 正の値が大きいほど、人気度の高いアイテムが正解時に上位に推薦される傾向が強い。
  - PRU・PRIともに、Top-K推薦リストに含まれなかった正解アイテムも評価対象とする。

</details>


<details>
<summary>"Balanced Quality Score: Measuring Popularity Debiasing in Recommendation(<strong>BQS</strong>)"</summary>

著者: Erica Coppolillo, Marco Minici, Ettore Ritacco, Luciano Caroprese, Francesco Sergio Pisani, Giuseppe Manco<br />
発表場所: ACM Transactions on Intelligent Systems and Technology (TIST)<br />
年度: 2024<br />
内容: 全体の推薦精度と非人気アイテムに対する推薦精度の変化を組み合わせ、人気バイアス軽減と推薦精度の維持の両立を評価する指標を提案。<br />
GitHub: https://github.com/EricaCoppolillo/BQS<br />

- BQS (Balanced Quality Score)
  - 数式:

    $$\Delta Q=Q_D-Q_B$$

    $$\Delta Q_L=Q_{D,L}-Q_{B,L}$$

    $$F(x)=\begin{cases}x & (x\geq0)\\x-(ax)^2 & (x<0)\end{cases}$$

    $$BQS=\frac{1}{1+\exp(-(F(\Delta Q)+F(\Delta Q_L)))}$$

  - 目的: 全体の推薦精度の維持と非人気アイテムの推薦精度の向上をどれだけ両立できているかを評価する。
  - $Q_B,Q_D$: 人気バイアス軽減前後の全体の推薦精度。
  - $Q_{B,L},Q_{D,L}$: 人気バイアス軽減前後の非人気アイテムに対する推薦精度。
  - $a$: 精度低下に対するペナルティ係数（$a>1$）。
  - 精度の向上は線形に評価し、精度の低下には二次関数によるペナルティを与える。
  - ベースモデルから推薦精度が変化しない場合は0.5となる。

</details>


<details>
<summary></summary>



</details>

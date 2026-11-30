# MAEN — 細胞の変化から、次に調べる候補へ

2026-11-30：MCF7のタンパク質実測画面で、別の測定グループだけに絞った類似候補も確認できます。もとの1位が同じ測定グループだった52条件では、次の候補が繰り上がります。[日本語](https://yuu-honda.github.io/maen-results/protein-response.html) / [English](https://yuu-honda.github.io/maen-results/protein-response-en.html) / [絞り込み後の集計](data/protein-similarity-cross-group.json)

2026-11-27：MCF7の実測画面で、選んだ条件とタンパク質の増減パターンが近かった別条件を最大5件表示します。比較できたタンパク質ID数も確認できます。[日本語](https://yuu-honda.github.io/maen-results/protein-response.html) / [English](https://yuu-honda.github.io/maen-results/protein-response-en.html) / [類似条件の集計](data/protein-similarity.json)

2026-11-22：MCF7に物質を加えた12時間後のタンパク質量を、溶媒だけの対照群と比べる画面を追加しました。78条件を切り替えて増加、減少、測定値の不足などを確認できます。[日本語](https://yuu-honda.github.io/maen-results/protein-response.html) / [English](https://yuu-honda.github.io/maen-results/protein-response-en.html) / [集計データ](data/protein-response.json)

今回の事後的な54/54・12/12は、不一致が1件でもあれば停止する全件確認を通った件数で、一致率の推定ではありません。元の文字列照合39/54・7/12を保持します。

The post-hoc54/54 and12/12 are counts passing an all-or-stop annotation gate, not estimated match rates; the original literal39/54 and7/12 remain.

2026-11-07：対応表本文を監査。GSE262419の名目6成分54行を確認しましたが、最初の文字列鍵対応39/54（主候補7/12）を保持し、別の事後的な位置表記診断では54/54・12/12の注釈座標が対応。実RNA列・処理経路は未確定で、数値解析は保留。次のがん研究の問いをMCF7一系と比較細胞への影響に絞りました。目標ベクトル・比較細胞・実データは未選定で、候補順位や薬効は未評価です。[日本語](https://yuu-honda.github.io/maen-results/rna.html#source-resolution) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#source-resolution) / [集計JSON](data/rna-source-resolution.json) / [二社検査記録](reviews/source-resolution-2026-11-07.md)。

The GSE262419 audit retains the strict literal joins of 39/54 and 7/12. A separate post-hoc well-spelling diagnostic gives 54/54 and 12/12 annotation-coordinate correspondences, without verifying actual RNA-column or processing provenance. The next qualitative question uses one MCF7 context and a non-tumorigenic comparator; targets, comparator datasets and a numerical protocol are not yet selected. No new RNA scoring or efficacy evaluation.

2026-11-03：異条件比較の設計とmetadata点検を追加。全6成分54記録から共通1 µMの4parabenを主設計候補に固定しましたが、選択部分集合の成分／plate表示の交絡と対照・原資料不足が残り、数値実行はHOLDです。[日本語](https://yuu-honda.github.io/maen-results/rna.html#condition-transfer-plan) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#condition-transfer-plan) / [集計JSON](data/rna-transfer-design.json) / [二社検査記録](reviews/condition-transfer-design-2026-11-03.md)。

A metadata-based transfer design retains all six targets and selects four parabens at the shared nominal dose of 1 µM. Compound and recorded plate label remain nested in the selected subset; controls and original references remain unresolved. Numerical preregistration is incomplete; no new RNA scoring or efficacy evaluation. Prior RNA results from the original source are known; this is not blinded design.

2026-10-29：全9成分のmetadata在庫を拡張。構造注釈候補6成分、名目細胞・6時間で4成分22記録、濃度一致0。別元実験の候補と条件差も併記します。RNA数値・食品や治療効果は評価していません。[日本語](https://yuu-honda.github.io/maen-results/rna.html#expanded-inventory) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#expanded-inventory) / [集計JSON](data/rna-expanded-inventory.json) / [二社検査記録](reviews/expanded-inventory-2026-10-29.md)。

Expanded to all pinned LINCS2020 beta metadata: six structurally annotated compounds, 22 same-cell-label/6 h records for four compounds, and zero exact-dose matches. External source candidates have differing conditions. No new RNA scoring or food/treatment efficacy evaluation.

2026-10-29: Added bilingual [cross-assay connection checks](https://yuu-honda.github.io/maen-results/rna.html#cross-assay-preflight): one shared compound, no matched caffeine doses in the checked inventory, original manifest unconfirmed. Metadata checks only; no new RNA values or retrieval scores. Previous results and scroll controls are preserved.

2026-10-28：**測定項目と旧978遺伝子の「対応辞書」を監査しました。** 別研究の注釈候補と22,484/22,537項目が名前で一致し、53は未対応。旧978では両ID一致976、Entrezのみ2、ID衝突0。両ID一致の112遺伝子は複数probeで、値の集約は未実施です。Probe_ID照合0も併記します。元研究固有のmanifest・配列・lotや研究間尺度、食品・治療の効果は確認していません。RNA数値を解釈・再採点せず、既存結果とスクロール表示を保持しています。[日本語](https://yuu-honda.github.io/maen-results/rna.html#gene-correspondence) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#gene-correspondence) / [集計JSON](data/rna-gene-correspondence.json)。

2026-10-28：**別の元研究内で、27投与条件のRNA逆検索を追加しました。** 単独1位50/324（15.43%）、20入替平均4.49%。一方、濃度＋配置の対照は5位以内とMRRでRNAを上回り、濃度だけの同点配分14.81%に対してRNA15.43%でした。caffeineの条件一致は1/36。旧2成分モデルの外部検証、食品や治療の効果には結びつけません。旧結果・CSS・スクロール表示は保持します。[日本語](https://yuu-honda.github.io/maen-results/rna.html#tempo-retrieval) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#tempo-retrieval) / [集計JSON](data/rna-tempo-summary.json)。

Within-study retrieval in a different source dataset retains 324 queries and 27 treatment conditions. RNA unique top1 is 50/324 (15.43%) versus a 4.49% mean across 20 coordinate permutations. Joint dose/position wins on top5 and MRR; dose-only fractional top1 is 14.81% versus RNA 15.43%. Caffeine exact-condition recovery is 1/36. This does not validate the earlier model across studies or establish food/treatment benefit. Earlier results and scroll behavior are preserved.

2026-10-27：**保存済み2成分スコアの全参照ペア診断を追加しました。** 6問い合わせ等重みの単独1位率は実RNA55.6%、旧入替え1通り65.7%、一定ラベル基準50.0%。参照組によって2/6件が変わりますが偏りは残り、実RNAの利点は示せません。全14組・28判定は独立実験ではありません。旧結果・CSS・スクロール動作は保持し、新RNAや食品・抗がんの効果は評価していません。[日本語](https://yuu-honda.github.io/maen-results/rna.html#reference-diagnostic) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#reference-diagnostic) / [集計JSON](data/rna-reference-summary.json) / [metadata可用性](data/rna-gap-metadata-summary.json)。


**2026-10-24 続編：固定した陽性対照4ラベルでは、実RNAが11/12件を識別しました。** 遺伝子位置の固定入替え20通りは平均27.5%（1〜6/12）、定数ラベルは各3/12、ウェル位置対照は2/12（同点10件）。選んだ有利な条件での技術的なラベル照合で、身近な成分・食品・抗がん効果を示すものではありません。前の2成分の陰性結果は保持しています。[日本語](https://yuu-honda.github.io/maen-results/rna.html#positive-controls) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#positive-controls) / [公開集計](data/rna-positive-summary.json) / [検査記録](reviews/rna-positive-2026-10-24.md)。

**2026-10-24：同じ2020版の追加照合は、実RNA3/6・入替え対照3/6（両方MRR0.75）でした。** 実RNAは全6件でケルセチン側を上位にしており、今回の条件でRNAの利点は示せませんでした。[日本語の追加結果](https://yuu-honda.github.io/maen-results/rna.html#current-release) / [English](https://yuu-honda.github.io/maen-results/rna-en.html#current-release) / [公開集計](data/rna-current-summary.json)。旧結果・未実施記録・全8例を保持しています。

2026-10-21：RNAの次段階の入力対応監査を日英ページに追加。旧版と2020再処理版で全記録・反復が揃わず、新しい数値照合は未実施です。[日本語](rna.html#crossgroup-preflight) / [English](rna-en.html#crossgroup-preflight) / [検査記録](reviews/rna-crossgroup-2026-10-21.md)。

2026-10-21 続編：[身近な成分のRNA実測検索](https://yuu-honda.github.io/maen-results/rna.html)（[English](https://yuu-honda.github.io/maen-results/rna-en.html)）へ進みました。GSE70138の厳密構造対応5成分・339署名から直接測定978ランドマーク遺伝子を取り込み、別のローカル研究用CLIでRNA変化を照合します。同研究内・別濃度の210件による記述的診断です。**測定群ラベルだけでも210/210件で同じ成分を特定でき、RNA変化と測定群の手掛かりを切り分けられません。独立した性能とは扱いません。** 正常状態の目標は未設定で、食品の効果・人体への到達は未検証、旧タンパク質検索とも未接続です。サイトは固定した研究デモと集計の閲覧のみで、入力・計算サーバーは公開していません。 [今回の二社検査・表示確認](reviews/rna-2026-10-21.md)

2026-10-21 資料照合初版の記録：[身近な8成分と測定資料をつなぐページ](https://yuu-honda.github.io/maen-results/everyday.html)（[English](https://yuu-honda.github.io/maen-results/everyday-en.html)）を追加しました。参照構造が対応する5成分にRNA署名メタデータ821行。別形・名称のみの記録や未対応も保持します。行数は独立実験数・効果の数ではありません。この初版時点ではRNA変化量・逆検索は未実施でした。後続の339署名とは範囲を区別し、食品の効果は引き続き未評価です。[二社の検査と公開対象](reviews/everyday-2026-10-21.md)

2026-10-15：接続の仕組みを[4段階のスクロール図](https://yuu-honda.github.io/maen-results/#workflow-animation)で説明しました。物質参照と別研究の入力条件を監査しましたが、新しい独立検索の数値結果はありません。[検査・修正記録](reviews/workflow-2026-10-15.md)

[日本語サイト](https://yuu-honda.github.io/maen-results/) / [English](https://yuu-honda.github.io/maen-results/en.html) / [更新履歴](CHANGELOG.md)

MAENは、細胞の実測データを使って仮説を絞る探索的な研究記録です。この公開リポジトリにはサイトのコード、方法の説明、数値の集計を置きます。計算用のコードは別の非公開リポジトリで管理しています。原表、全タンパク質・遺伝子プロファイル、個別条件の結果、用量表、細胞の割り当てや保留IDはここに配布しません。

日英サイトの6つの説明図は、下へのスクロールで進み、上へのスクロールで戻り、ページを止めるとその位置で止まります。スクロールは説明の順序を操作するもので、実験の時間経過を示しません。JavaScript無効・動きを減らす設定・印刷では最終状態を静止表示します。

## タンパク質署名から応答の根拠への接続

[接続の流れ](https://yuu-honda.github.io/maen-results/#workflow)を追加しました。別の研究用CLIで、互換性を宣言した現在／目標のタンパク質量の差を作り、既存78条件を検索し、PRISM・CTRPの既存集計を参照します。30条件の元名称に注釈上の対応があり、48条件は未解決のまま保持します。化学構造・塩・試料の同一性は未確認です。検索順位は応答根拠で変えず、総合的な効き目の点数も作りません。

元S3先頭の公開済み・使用済みの8-azaguanine署名（35遺伝子）による接続デモを固定しています。正常状態の目標や新しい独立性能確認ではなく、対応する正解条件も付けられないため再発見精度は計算しません。[公開集計](data/pipeline-summary.json)は件数と由来だけで、問い合わせの遺伝子プロファイルや条件順位は含みません。元の応答集計は選択的710＋広い一次活性202件のみなので、収録されない物質を無効・不活性・未測定とは判断しません。正常細胞、曝露、現行承認、機序は未評価で、RNAモデルも候補通過条件には使いません。サイト上での入力・検索計算はありません。

English: The [connected research workflow](https://yuu-honda.github.io/maen-results/en.html#workflow) prepares a target-minus-current protein signature, retrieves known conditions, and attaches provisional source-label response references without changing the similarity order. The fixed previously used S3 example demonstrates connection behavior only. Chemical identity, healthy-state restoration, normal-cell effects, human exposure and efficacy remain unverified. Only aggregate counts and provenance are public.

## 既存化合物の感受性パターンを調べる

PRISM Repurposing 19Q4（Broad Institute、CC BY 4.0）の公開データから、一部のがん細胞株で対照比の生細胞量指標が低下する化合物を選びました。一次hitは対照比30%未満の株です。このviability指標は増殖停止と細胞死を区別しません。二次とCTRP v2（NCI CTD² Network）で確かめるのは、一次hit群のAUCが他の株より相対的に低いことです。同じ株が再び30%未満になったことや、絶対的な効果・細胞死の再現ではありません。初版はデータ取得前に固定し、v1aは配布元説明の読取り後・応答値アクセス前、v1bはinventoryの行ラベル処理で停止した後・応答統計前に修正しました。v1bをすべての値アクセス前とは扱いません。閾値は変えず、一度だけ実行しました。

| 段階 | 化合物数 |
|---|---:|
| ① 一部の株で生細胞量指標が低下（一次） | 710 |
| ② 二次でも相対的に高感受性（判定できた638のうち） | 311 |
| ③ CTRPの相対順位基準も満たす（判定できた105のうち54、②も通ったもの） | 50 |

AUCを各化合物で一度だけ入れ替えた補助対照では、②で8、③で1が通りました。個別候補のp値・真陽性率・FDRは推定していません。95%区間はhit/non-hit各群の細胞株を再抽出する記述的な500回bootstrapで、同じ由来の系列や共有測定条件の依存を補正していません。一次濃度は名目2.5 µMが中心ですが、候補710のうち646が記録上2.5 µM、範囲は1.04〜5.0 µMです。

サイトの47化合物は、旧Repurposing HubでLaunchedと注釈され、用途にoncology・malignancyを含むものを除いた表示用集合です。現行の国別・ヒト用非がん承認薬として照合していません。動物用の記録がある[valnemulin（EMA）](https://www.ema.europa.eu/en/medicines/veterinary/EPAR/econor)・[tilmicosin（FDA）](https://www.fda.gov/animal-veterinary/cvm-updates/fda-approves-first-generic-tilmicosin-phosphate-aqueous-concentrate-swine)を含み、[trifluridine/tipiracil＋bevacizumab併用のFDA承認発表](https://www.fda.gov/drugs/drug-approvals-and-databases/fda-approves-trifluridine-and-tipiracil-bevacizumab-previously-treated-metastatic-colorectal-cancer)のようにがん適応を含む場合もあります。今回の単剤培養実験と臨床製剤は区別します。47の行・数値・順序は元の集計を保持しています。

この47ではsimvastatinとnintedanibが③まで通りました。同じ薬効クラスが残ることは構造・標的と感受性の関連を調べる仮説で、共通機序の確認ではありません。陽性対照は5剤中3剤が基準を満たし、disulfiramとtepoxalinは②で基準未達でした。skinの組織注釈は皮膚由来を表し、組織型やBRAF変異は照合していません。CTRPは別アッセイですが、Broad Instituteと多数の細胞株を共有し、別施設・未使用細胞群での検証ではありません。

**培養がん細胞での結果で、人での効果・安全性・曝露・正常細胞への影響は未確認です。この結果を理由に、薬を飲んだり治療を変えたりしないでください。** 次は現行承認・製剤・対象種と曝露の照合、作用機序の仮説検証を別に事前登録して行います。凍結したJSONの旧フィールド名と数値は変更せず、表示と解釈を訂正しています。

[転用候補の集計 JSON](data/repurposing-summary.json) / [PRISM Repurposing 19Q4](https://doi.org/10.6084/m9.figshare.9393293.v4) / [Corsello et al. 2020](https://doi.org/10.1038/s43018-019-0018-6) / [CTRP v2（NCI CTD²）](https://studycatalog.cancer.gov/#/dataset/CTD2_066)

The results published here are in whole or part based upon data generated by the Cancer Target Discovery and Development (CTD²) Network (https://ocg.cancer.gov/programs/ctd2/data-portal) established by the National Cancer Institute’s Office of Cancer Genomics.

## タンパク質の変化から投与条件を再発見する

MCF7乳がん細胞を処理12時間後に測定した公開研究を使います。78投与条件を、一方の生物学的反復のタンパク質量の変化から他方で検索し、逆方向も実行しました。正解は同じ物質・同じ用量の条件です。測定されたタンパク質量を比べるもので、結合や活性を直接測りません。

| 検索方法 | 1位で再発見 | 5位以内で再発見 | MRR |
|---|---:|---:|---:|
| 実測のタンパク質変化 | 109/156（69.9%） | 149/156（95.5%） | 0.79991 |
| 欠損位置だけ | 26/156（16.7%） | 118/156（75.6%） | 0.38630 |
| 観測値を入れ替え | 1/156（0.6%） | 10/156（6.4%） | 0.06149 |
| ランダム順位の期待値 | 1.28% | 6.41% | 0.06334 |

MRRは正解順位の逆数の平均です。全156問い合わせで、正解を含む78候補すべてを採点できました。欠損位置だけでも5位以内75.6%となるため、測定グループの情報が検索の手掛かりになっています。同じ研究・共有DMSO対照に依存した反復であり、独立施設や未知物質での性能を証明する結果ではありません。観測値の入れ替えは1回の診断で、置換検定やp値ではありません。

著者が選別・使用済みの外部20署名も検索しました。候補があったのは19件、なかったのは1件です。物質名をカタログに対応できた11件だけで正解再発見を評価し、1位6/11、5位以内7/11でした。残る9件は物質同定が未確定かカタログに存在せず、正解率の分母に含めていません。この確認も未使用の独立最終検証ではありません。

手順は2026年10月6日、結果計算前のcommit `012e2c5`で固定しました。XLSX解析6.498秒、計算1.558秒で、取得・描画・JSON保存は含みません。41テスト成功はローカル実行の記録です。公開サイトは集計の閲覧と比較に対応し、任意の入力から物質を検索するバックエンドは公開していません。

[タンパク質検索の公開集計](data/protein-summary.json) / [原論文](https://doi.org/10.1016/j.jpha.2023.08.021) / [本文・方法](https://pmc.ncbi.nlm.nih.gov/articles/PMC10859532/) / [MS登録 PXD043263](https://proteomecentral.proteomexchange.org/cgi/GetDataset?ID=PXD043263)

本文はCC BY-NC-ND 4.0で、補足データ固有の別ライセンスは確認できていません。原Excel表や全派生行列は再配布せず、出典、MAENの方法説明、数値の集計を掲載します。S2の正の数値を薬剤/DMSOの量比と解釈したのは本文の方法に基づく仮定で、Excel見出しに単位が明記されているわけではありません。欠損は0に補完しません。

## RNA特徴から薬剤応答を予測する

以前から使っている44開発細胞・重複する20分割に、組織モデルの調整とRNA入れ替え対照を追加しました。MAEはpGI50の誤差で、小さいほど良い値です。

| モデル | 平均MAE |
|---|---:|
| 薬剤平均 | 0.60794 |
| 組織（係数10固定） | 0.59465 |
| 組織（学習内CV調整） | 0.61016 |
| 分子（RNA） | 0.55093 |
| RNAを入れ替えた分子対照 | 0.60766 |

分子モデルは調整組織モデルとRNA入れ替え対照のそれぞれに対して19/20分割でMAEが小さくなりました。この20分割は独立試行ではなく、有意差や因果効果を意味しません。RNA入れ替えは組織の情報も壊し、モデルの調整候補数も異なります。同一GI50の独立確認は未完了で、保留細胞は評価していません。別endpointのGDSC1転移評価は下記に示します。

追加手順は計算前のcommit `ce5a4fb`で固定しました。キャッシュ解析と20分割評価は17.237秒、ダウンロード・描画・GitHub反映は除きます。21テスト成功はローカル実行で、CI実績ではありません。既存の3モデル・20分割の集計は変更せず保存しています。その旧評価では、依存コードと環境の追加固定は結果の後でした。

[追加対照の公開集計](data/controls-summary.json) / [旧3モデル・20分割集計](summary.json) / [以前の結果](history/2026-10-06-robust-20/index.html) / [CellMiner](https://discover.nci.nih.gov/cellminer/)

## 最初の固定外部RNA順位転移評価

NCIの44開発細胞だけで学習したRNAモデルを、全NCI-60モデルと既知の同一由来・派生モデルを除いたGDSC1で、一度評価しました。外部応答アクセス前に手順・予測・対応表・入力hashを固定しました。RNA適格418細胞、応答対応387細胞/1,962組、濃度範囲内の主評価340細胞/1,047組です。

| 主評価モデル | 6薬剤macro Spearman ρ | 95%記述的bootstrap区間 |
|---|---:|---|
| RNA | 0.06165 | −0.02069〜0.12753 |
| 組織・固定 | 0.10317 | 0.02903〜0.17933 |
| 組織・NCI内部CV | 0.10317 | 0.02903〜0.17933 |

RNA−組織の対応付き差は−0.04152（95%区間−0.11405〜0.01943）。差の区間はゼロを含み、今回の外部条件ではRNAの優位は確認できませんでした。薬剤平均の薬剤内相関は未定義で、0と比較しません。組織CVが係数10を選び、固定組織と同じ予測になっています。全6薬剤を掲載し、由来群単位で500回、同じ抽出を各モデル・薬剤に使った95%percentile区間を示します。

事前指定の範囲外込み副結果はRNA0.18051、組織0.13146で比較の方向が変わります。主評価から除外した915組はfitted IC50が濃度範囲外にあるもので、真の打ち切りflagではありません。副結果の区間は未計算で、主評価へ昇格させません。NCI48時間増殖GI50とGDSC72時間viability IC50は異なるendpointで、元のMAEと直接比較しません。

固定commitは学習`da5624f`、外部予測・手順`21677bb`、最終対応`c961cdb`。CPU1スレッドの解析＋評価12.596秒。76ローカルテストはRNA/core/external56件と別protein環境20件の合計で、CI実績ではありません。別実装で順位と500bootstrapを監査し一致しました。正常細胞の毒性・選択性・臨床効果は未検証です。今後この閲覧済み集合で調整する場合は開発集合とし、性能確認には別の未使用データが必要です。

[全6薬剤・主/副結果の公開集計](data/external-summary.json) / [GDSC測定仕様](https://depmap.sanger.ac.uk/documentation/datasets/drug-sensitivity/) / [RNA仕様](https://depmap.sanger.ac.uk/documentation/datasets/expression/) / [Sanger利用方針](https://depmap.sanger.ac.uk/documentation/data-usage-policy/)

## 転移の開発診断

外部評価の結果を見た後、同株の測定間一致、RNA入力間の出力一致、組織Known/Unknown、範囲外fitを分けて調べました。新しい盲検性能評価ではなく、原因を一意に決める診断でもありません。

| 診断 | 対象 | 結果（記述的区間・差） |
|---|---|---|
| 同株NCI GI50 / GDSC IC50（範囲内） | 158組・48モデル/由来群・6薬剤 | 0.27041 / 0.06319〜0.44541 |
| 同株RNAを替えた固定モデル出力 | 18モデル/由来群・6薬剤 | 0.94083 / 0.86481〜0.96237 |
| Known RNA / 組織・固定 | 455組・147モデル/由来群・6薬剤 | 0.09191 / 0.15462（差−0.06272の区間−0.14476〜0.02674） |
| Unknown RNA / 組織 | 592組・193モデル/由来群 | RNA0.00034、組織は未定義（集計可能0薬剤） |
| 範囲外fit RNA / 組織・固定 | 915組・348モデル/由来群・6薬剤 | 0.18398 / 0.09643（差+0.08755の区間−0.01389〜0.19757） |

同株RNAの遺伝子別ρは442遺伝子で中央値0.76891。選択500遺伝子のうち493が対応し、欠損8・一定50を別記します。出力の順位はよく保たれますが、Sanger−NCIの平均予測差は6薬剤すべて負です。順位一致は水準の一致や応答予測精度を保証しません。18株のうち16株は固定モデルの学習44株にも含まれ、2株は学習外です。この橋渡し18株を独立コホートへ追加しません。KnownだけでもRNA優位は未確認で、範囲外の差の区間も0を含みます。同株測定間の相関はモデルの数学的な上限ではありません。

v1は実診断を行っていません。v2をcommit `365d39f`に固定後に一度実行し、過去の外部点推定を再現した後、重複読取りを含むRNA段階で60秒soft capを超え、65.188秒で停止しました。原応答をプログラムが抽出しRNA処理も始まっていたこと、開始・失敗記録を保存したことを開示します。v3はGDSCとNCI RNAの読み取りを各一回にする技術修正のみ。commit `b621429`に固定・push後、26入力のhashを照合し、同じモデル・指標・500bootstrap・seed・1thread・60秒制限で20.989秒で完了しました。RNA/core/diagnostic82件と別protein環境20件、計102件がローカルで成功しています。

[全6薬剤・主/副/感度診断の公開集計](data/diagnostics-summary.json) / [診断セクション](https://yuu-honda.github.io/maen-results/#diagnostics)。次の性能確認はendpoint・測定条件を確認できる未使用データで、対象・変換・指標を先に固定します。

## 到達点と次の検証

今の到達点は、実測された細胞の変化から、次に調べる候補を絞るための比較です。未知物質の応答予測、正常細胞への回復、がん細胞だけへの選択毒性、人体での安全性や治療効果は評価していません。次に必要なのは、別施設・別細胞の摂動データ、物質構造と投与条件の対応、正常細胞とがん細胞を並べた測定、そして実験による検証です。

## English overview

MAEN records three exploratory research lines: RNA-based drug-response prediction, retrieval of measured treatment conditions from protein-abundance changes, and relative-sensitivity screening of existing compounds. A provisional connector now references existing response evidence alongside protein retrieval without changing the similarity order. The public repository contains website code, methods and numerical aggregates. Benchmark code is private; source workbooks, full profiles, individual conditions, doses and cell assignments are not redistributed.

Protein retrieval recovered the exact treatment condition at rank 1 in 109/156 queries and within the top 5 in 149/156. Missing-mask retrieval alone reached 118/156 in the top 5, showing that measurement-group information remains a strong clue. The two replicates share a study and DMSO controls. Of 20 previously selected literature signatures searched, 19 had candidates; identity accuracy used only the 11 mapped signatures, with 6 top-1 and 7 top-5 hits. This is not an independent final validation. The procedure was frozen before scoring; 41 tests passed locally.

The additional RNA comparison reused 44 previously viewed development cells over 20 overlapping splits. Mean MAE was 0.55093 for the molecular model, 0.61016 for the cross-validated tissue model and 0.60766 for the shuffled-RNA control. Split wins are descriptive, not independent trials or significance tests. The additional procedure was frozen before scoring; 21 tests passed locally. Same-GI50 independent confirmation and therapeutic efficacy remain unverified. The frozen cross-endpoint transfer is reported below.

The first frozen NCI→GDSC1 cross-endpoint ranking test is complete: primary RNA macro rho 0.06165 versus tissue 0.10317 across six drugs, with paired difference −0.04152 (95% descriptive interval −0.11405 to 0.01943). RNA superiority was not established. The prespecified all-finite secondary analysis includes 915 out-of-range fits and reverses the point-estimate difference (RNA0.18051, tissue0.13146); it does not replace the primary. Fixed and CV tissue predictions are identical because NCI-only CV selected shrinkage10. The 418 RNA-eligible models become 387 matched models and 340 in-range models. No external fitting, original profiles, individual predictions or clinical claim is included. See [the full aggregate](data/external-summary.json).


Development diagnostics on the already viewed data found same-cell response macro rho0.27041 (95% descriptive interval0.06319–0.44541) and frozen-output agreement0.94083 (0.86481–0.96237) after replacing RNA profiles in18cells. Prediction levels still shift down for all six drugs. Known tissues alone do not establish RNA superiority; Unknown tissue correlations remain undefined, and the out-of-range paired difference interval crosses zero. Measurement concordance is not a mathematical ceiling or a causal explanation. v2 timed out after raw response/RNA program access; the preserved failure was followed by a disclosed one-pass v3 registration, frozen and pushed before scoring, with unchanged numerical rules. See [all diagnostic aggregates](data/diagnostics-summary.json).

**免責事項**：個人の趣味の研究記録で、コード・計算・文章は主にAIを使って作成しています。専門家の監修・査読はなく、正確性は保証しません。医療上の助言ではなく、掲載内容の利用により生じた損害について責任を負いません。NCI、ウェルカム・サンガー研究所（GDSC・Cell Model Passports）、MCF7タンパク質研究の論文著者、ProteomeXchangeなど、データ提供元とは無関係です。[サイトの免責事項](https://yuu-honda.github.io/maen-results/#disclaimer)を参照してください。

2026-11-04：[原資料の確認](https://yuu-honda.github.io/maen-results/rna.html#source-readiness)を追加。公式v2.0 manifestと元研究の保存済み4表の各22,537行名が集合一致しました。実使用参照版・処理段階の対応は未確定で、新規RNA値は未取得・未読、元研究の過去結果は既知です。盲検の設計ではありません。

The [source-verification update](https://yuu-honda.github.io/maen-results/rna-en.html#source-readiness) records the archived manufacturer manifest, complete cached original-label set matches and unresolved processing provenance. No new RNA values were acquired/read; prior original-study results are known and the design is not blinded. The numerical protocol remains incomplete.

# 離散制御器合成における計算空間爆発抑制のための段階的な LTS の最小化

KBSE 2025年11月の発表に関連する研究資料です。Java 製の制御器合成ツール [MTSA](https://mtsa.dc.uba.ar/) を改修し、段階的離散制御器合成にラベル付き遷移システム（LTS）の最小化を組み込みました。自動倉庫管理のロボット3台モデルでは、合成中の最大状態数を **489,212 から 115,348 に削減（76.4%減）** しました。

[発表スライド](KBSE2025%E7%99%BA%E8%A1%A8%E8%B3%87%E6%96%99.pdf) · [論文 PDF](out/KBSE2511.pdf) · [論文原稿](KBSE2511.tex)

## 手法と実装

離散制御器合成は、環境の振る舞いと安全性要求を入力として、要求を満たす制御器を求める手法です。複数のモデルを組み合わせると、合成時に扱う状態数が急増することがあります。

提案手法では、部分合成で得られた制御器の LTS を、同じ事象列を表すより小さな LTS に置き換え、後続の部分合成に渡します。MTSA の段階的合成処理に既存の最小化処理を組み込み、最小化の有無による状態数・遷移数・メモリ使用量・計算時間の違いを評価しました。

- [`HPWindow.java`](mtsa_minimise/maven-root/mtsa/src/main/java/ltsa/ui/HPWindow.java#L2337) の `stepwiseSynthesis` では、部分合成後に最小化の要否を判定し、得られた制御器を次の段階に渡します。公開版の `checkMinimise` は、入力モデルの遷移数などを使って最小化する段階を選びます。
- [`TransitionSystemDispatcher.java`](mtsa_minimise/maven-root/mtsa/src/main/java/ltsa/dispatcher/TransitionSystemDispatcher.java#L1104) の `minimise` が、合成したモデルの最小化を実行します。

## 評価結果

[論文原稿の評価節](KBSE2511.tex)に掲載した4条件の最大状態数です。

| 評価モデル | 最小化なし | 最小化あり |
| --- | ---: | ---: |
| ヘッドカウント制御（5部屋） | 15,725 | 12,350 |
| ヘッドカウント制御（6部屋） | 60,131 | 36,172 |
| 自動倉庫管理（ロボット3台） | 489,212 | 115,348 |
| 自動倉庫管理（ロボット4台） | 670,320 | 228,228 |

4条件すべてで状態数と遷移数が減りました。メモリ使用量と計算時間は自動倉庫管理で減少し、ヘッドカウント制御では増加しました。最小化自体にも処理コストがかかるため、どの段階で適用するかが課題です。

## 実験資料

| 資料 | 内容 |
| --- | --- |
| [実験モデル](%2AExperimentModels/) | ヘッドカウント制御（ArtGallery）や自動倉庫管理（KIVA）の `.lts` ファイル |
| [最小化ありのログ](result250804/minimise/) | 最小化を適用した合成の出力 |
| [最小化なしのログ](result250804/unminimise/) | 比較用の合成の出力 |
| [表の LaTeX ソース](table.tex) | 実験結果をまとめた表 |

## MTSA のビルド

JDK 21、Maven 3.9、Git LFS を用意し、リポジトリのルートで次を実行します。`git lfs pull` はビルドに必要な Synoptic の JAR を取得します。

```sh
git lfs pull
cd mtsa_minimise/maven-root/mtsa
mvn -Dmaven.test.skip=true package
java -Xmx10g -jar target/mtsa-1.0-SNAPSHOT.jar
```

ベースとなったツールはブエノスアイレス大学などで開発された [MTSA](https://git.exactas.uba.ar/lafhis/mtsa) です。

山口 友輝・山内 拓人・平野 貴規・鄭 顕志

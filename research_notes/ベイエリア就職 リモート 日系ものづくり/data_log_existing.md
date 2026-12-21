# data_log_existing: orgs.json → orgs_existing.json

- 入力: artifact/orgs.json(276件、変更していない)
- 出力: artifact/orgs_existing.json(256件、1行1件、UTF-8)
- 根拠: このフォルダの01〜06と08・09、以前のノート(ベイエリア モントレー 就職リサーチ)、既存データ。ウェブ検索はしていない
- 新しいフィールド: cont, policy, sites, nikkei, parent, jp

## 削除したもの(sector "gig"、20件)

Staffmark, TriCom Quest, Insight Global, Mercor, OpenTrain AI, AfterQuery, Handshake AI, Outlier (Scale AI), SaidGig, JT AI Labs, SME Careers (parailabs), Aquent, Robert Half, Creative Circle, Actalent, TEKsystems, Kforce, Magnit, Upwork, CAD Crowd

## 件数(前 → 後)

| 項目 | 前(276) | 後(256) |
|---|---|---|
| fit | A 21 / B 119 / C 136 | A 8 / B 28 / C 220 |
| cont | なし | H 5 / M 59 / L 192 |
| zone | north 96 / remote 72 / southbay 53 / monterey 35 / santacruz 20 | north 95 / southbay 50 / remote 37 / monterey 35 / santacruz 20 / us 19 |
| work | onsite 180 / remote 48 / mixed 38 / hybrid 10 | onsite 173 / mixed 35 / remote 34 / hybrid 14 |
| verified | true 168 / false 108 | true 155 / false 101 |
| nikkei | なし | true 28 |
| jp | なし | help 22 / req 8 / pref 3 / 空 223 |

sector: 前 = aec3d 48 / design 45 / mobility 30 / hardware 30 / japan 30 / edu 24 / gig 20 / fab 14 / exhibit 13 / agtech 11 / public 8 / research 3
後 = aec3d 47 / design 34 / edu 24 / consumer 23 / hardware 23 / mobility 21 / japan 16 / fab 15 / exhibit 13 / agtech 11 / industrial 11 / research 8 / public 7 / semi 3

fitの移り方: B→C 90、A→B 8、A→C 7、A→A 4、B→A 3、C→B 2、C→A 1

## 主な変更

- fit A(8件): Joby, Apple, Google Platforms & Devices, Muon Space, Meta Reality Labs, Oura, Fictiv, Xometry
  - cont H: Fictiv, Muon Space, Oura, Xometry(いずれもA)、Higharc(B、完全リモートだが今はデザイン系の求人なし)
  - Joby, Apple, Google, Metaは cont M(週3日前後の出社、米国に複数拠点)
- 地元のモントレー・サンタクルーズの職は、転居で終わるためほぼC。MBARI、水族館、UCSC、Santa Cruz Bicycles、Specialized、Heron Power、Universal AudioはB
- zone "remote" → "us": Shapr3D, Villa Homes, Plant Prefab, Boxabl, CADDi, Protolabs, Formlabs, Bambu Lab, Steelcase (HNI), Apptronik, Agility Robotics, O-ID, TX Inc. (Telexistence), UnlimiTech, MUJI USA, LA Career Forum, Denso, Desktop Metal, Glowforge
  - "us" は海外の拠点にしか職がない企業(Shapr3D=ブダペスト、Bambu=深圳、O-ID・Telexistence・UnlimiTech=東京)にも使った
- zone "north" → "remote": Autodesk, Fictiv
- Backflip AIは "remote" → "north"(SFで出社)
- sector "japan" は支援団体だけ(JETRO、領事館、Pasona、Quick USA、A-Staffing、VC、キャリアフォーラムなど)。メーカーや研究所は業種のsectorに入れ、nikkei true
  - HRIとTRIは研究職が中心でC
  - Woven by Toyotaは jp pref
- 主なニュースと注意点
  - Panasonic Well: 2026年3月31日付で事業を終了
  - Archer: 2026年12月にWiskの買収を完了、約20%の削減を届け出
  - Wisk: 約306人分の職に影響
  - Redwood Materials: 2026年4月に約10%を削減
  - Lucid: 2026年2月に12%、6月に18%を削減
  - CADDi: 米国の職はシカゴで週5日出社
  - Denso: 職は通勤圏の外
  - Shaper Tools: Festoolへ統合
- what/why: 2文のものを1文にまとめ、whyは「転居後も続くか」を軸に書き直した
- 古い評価への言及を削除(例:「06ではA/Bと評価」)

## 問題・注意

- aec3dのソフト企業の多く(Chaos, Kaedim, D5 Render, TestFit, Hypar, cove.tool, Augmentaなど)は、リモートの根拠が背景知識だけ
  - cont Mは「交渉できそう」という程度。policyは空にした
- AppleとGoogleの出社方針、Metaの給与は報道や集計サイト由来で、求人票では確かめていない
- Built Inの「In-Office/Hybrid/Remote」表示は当てにならない(NVIDIAのリモートのサプライヤー品質職など)ため、cont Hの根拠には使っていない
- Coverは zone remote / cont M のままだが、リモート可否は背景知識だけ
- 所在地の都市が不明なもの(Quilt, Bedrock, Agility, Desktop Metal)は "Bay Area" や "US (location unverified)" のままにした

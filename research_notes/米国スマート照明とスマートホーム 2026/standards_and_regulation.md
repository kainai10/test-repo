# 米国スマートホーム／スマート照明を形づくる「通信規格・相互運用性・セキュリティ／プライバシー規制」（2026年12月21日時点）

*調査方法の注記：このセッションでは WebFetch が fcc.gov と matteralpha.com で名前解決エラーになり（ネットワーク許可外）、ページ本文を直接読めなかった。以下の事実は主に Web 検索結果の要約（各URLの抜粋）に基づく。一次資料（CSA、FCC、Thread Group）の本文を確認できていない項目は、その旨を明記している。日付が食い違う項目は両方の情報源を併記した。*

---

## Q1. Matter：2025〜2026年のバージョンと追加機能、認証製品数、残る課題

### Takeaway
Matter は2025〜2026年に 1.4.1 → 1.4.2 → 1.5 → 1.5.1 → 1.6 → 1.6.1 と更新が続いた。最大の節目は2025年11月の 1.5（カメラ・ドアベル、シャッター・ガレージなどの「クロージャー」、電気料金と連動するエネルギー管理）と、2026年6月の 1.6（NFCで設定、複数の管理アプリが1つのネットワークを共同管理する「Joint Fabric」）。仕様は速く進んでいるが、Apple・Google・Amazon の対応は遅れており、「仕様にある機能が自分のアプリで使えない」状態が続いている。認証製品は（独立サイトの集計で）約13,600モデルで、その4割強が照明。

### Cited Findings

**バージョンの流れ（古い順）**
- 【背景・2024年の情報】Matter 1.4 は2024年11月5日にリリース。家庭用ルーター／アクセスポイント（HRAP：Wi-Fiルーターと Thread ボーダールーターを一体化した機器）の標準定義、太陽光インバーター、家庭用蓄電池、ヒートポンプ、給湯器のデバイスタイプ、「Enhanced Multi-Admin（強化版マルチアドミン）」を追加 — [Silicon Labs](https://www.silabs.com/blog/matter-1-4-continues-the-csas-commitment-to-unifying-the-home); [CSA](https://csa-iot.org/newsroom/matter-1-4-enables-more-capable-smart-homes/); [Hackster.io](https://www.hackster.io/news/matter-1-4-brings-support-for-solar-power-battery-storage-heating-systems-and-more-941aad084d7e); [CNX Software](https://www.cnx-software.com/2024/12/03/matter-1-4-specification-released/)
- 【背景・2024年の情報】Matter 1.4 認証のルーターは Thread ネットワークの認証情報を安全に保存・共有できる — [CSA（Matter 1.4）](https://csa-iot.org/newsroom/matter-1-4-enables-more-capable-smart-homes/)（検索結果の要約に基づく）
- Matter 1.4.1（2025年5月）：設定（オンボーディング）の改善が中心。①マルチパック製品を1つのQRコードでまとめて登録できる「複数デバイスQRコード」（対応するコミッショナー＝登録側アプリ／ハブが必要）、②NFCタグに登録情報を埋め込み、スマホをかざして登録する「タップ・トゥ・ペア」（壁スイッチや天井照明など設置後にQRコードが見えない製品向け）、③アプリ内同意を含む「強化セットアップフロー」— [Android Central](https://www.androidcentral.com/accessories/smart-home/matter-1-4-1-minor-release-smart-home-setup-easy); [Chrome Unboxed](https://chromeunboxed.com/matters-new-update-looks-to-fix-the-often-tricky-smart-home-setup-experience/); [Forbes](https://www.forbes.com/sites/paullamkin/2025/05/07/latest-matter-update-focuses-on-smoother-smart-home-setup/); [HomeKit News](https://homekitnews.com/2025/05/07/csa-offers-user-friendly-features-with-matter-1-4-1/)
- Matter 1.4.2（2025年8月11日）：Matter ネットワークのセキュリティ強化と、既存の挙動の標準化によるネットワーク改善が中心の小規模更新 — [Wikipedia: Matter (standard)](https://en.wikipedia.org/wiki/Matter_(standard))
- Matter 1.5（2025年11月20日）：
  - **カメラ**：カメラ／ビデオドアベル／インターホンを正式にサポート。映像・音声のライブ配信は標準技術 WebRTC を使用し、複数ストリーム、パン・チルト・ズーム（PTZ）、検知ゾーン・プライバシーゾーン、常時録画／イベント録画をカバー。Wi-Fi・PoE・有線Ethernet接続のカメラに対応 — [CEPro](https://www.cepro.com/news/connectivity-standards-alliance-releases-matter-1-5-adding-cameras-closures-and-new-energy-features/623552/); [Neowin](https://www.neowin.net/news/matter-15-brings-support-for-cameras-soil-sensors-and-closures-to-your-smart-home/); [microcontrollertips](https://www.microcontrollertips.com/matter-1-5-adds-camera-support-enhanced-closures-and-energy-management-data/); [Android Central](https://www.androidcentral.com/accessories/smart-home/the-fall-matter-1-5-upgrade-finally-adds-live-camera-feeds-audio-stream-support)
  - **クロージャー（開閉物）**：シェード、ドレープ（カーテン）、オーニング、ゲート、ガレージドアを1つのカテゴリに統合。1つのクロージャーを複数の「Closure Panel」で構成でき、パネルごとに異なる動きを表現可能 — [CEPro](https://www.cepro.com/news/connectivity-standards-alliance-releases-matter-1-5-adding-cameras-closures-and-new-energy-features/623552/); [Matter Alpha](https://www.matteralpha.com/industry-news/matter-1-5-introduces-camera-support-finally)
  - **土壌センサー**を追加 — [Neowin](https://www.neowin.net/news/matter-15-brings-support-for-cameras-soil-sensors-and-closures-to-your-smart-home/)
  - **エネルギー管理**：リアルタイム／予測の電気料金、料金体系（タリフ）、電力網の炭素強度を機器が共有・反応できる。新デバイスタイプ「Electrical Energy Tariff」、スマートメーター機能の拡張（複雑な料金体系、過去の消費量、系統接続条件・電力上限）— [CSA（Matter 1.5）](https://csa-iot.org/newsroom/matter-1-5-introduces-cameras-closures-and-enhanced-energy-management-capabilities/); [Silicon Labs](https://www.silabs.com/blog/matter-1-5-for-next-generation-smart-homes)
  - **TCP通信**の完全サポートと大容量メッセージ処理（映像配信や高速なファームウェア更新のため）— [Microwaves & RF（Silicon Labs技術解説）](https://www.mwrf.com/technologies/communications/wireless/article/55368135/silicon-labs-matter-15-technical-analysis-tcp-vision-and-energy-management)
  - 仕様・SDK・テストツールはまずCSA会員企業向けに提供 — [CEPro](https://www.cepro.com/news/connectivity-standards-alliance-releases-matter-1-5-adding-cameras-closures-and-new-energy-features/623552/)
- 【参考】電力網イベント（デマンドレスポンス）については、OpenADR 3.0 と Matter の連携デモが CSA 記事で紹介されている（1.5 自体が系統イベント用クラスタを定義したかは未確認）— [CSA](https://csa-iot.org/newsroom/matter-enabling-universal-grid-friendly-integration-for-energy-smart-appliances-and-more/)
- Matter 1.5.1（2026年3月31日）：保守リリース — [The Gadgeteer](https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/)（検索要約経由。CSA一次資料は未確認）
- Matter 1.6（2026年6月17日）：新しいデバイスカテゴリは無い「機能特化」リリース。
  - **NFCコミッショニング**：双方向NFCで登録でき、デバイスの電源投入前でも可能（Bluetoothや外部電源なしで設定できるとの報道あり）— [CSA（Matter 1.6）](https://csa-iot.org/newsroom/matter-1-6-enables-more-intuitive-setup-multi-ecosystem-experiences-and-context-driven-control/); [MacRumors](https://www.macrumors.com/2026/06/17/matter-1-6-specification/); [iot01](https://iot01.com/signals/matter-1-6-release)
  - **Joint Fabric**：1.4 の Enhanced Multi-Admin を発展させ、ユーザーが許可した複数のコントローラー（例：Apple Home と Google Home）が「1つの共有Matterネットワーク」を共同管理できる。従来は別々のファブリック（管理単位）間でデバイスを共有する方式だった — [matter-smarthome.de](https://matter-smarthome.de/en/development/matter-1-6-shared-fabrics-and-smarter-thermostats/); [MacRumors](https://www.macrumors.com/2026/06/17/matter-1-6-specification/)
  - サーモスタットの「提案（suggestions）」機能、証明書失効情報を小さな独立パーティションで管理、デバイス状態通知とセキュリティの改良 — [CSA（Matter 1.6）](https://csa-iot.org/newsroom/matter-1-6-enables-more-intuitive-setup-multi-ecosystem-experiences-and-context-driven-control/); [IoT M2M Council](https://iotm2mcouncil.org/iot-library/news/iot-newsdesk/matter-1-6-eases-network-administration/)
  - 別仕様として「Product Security 1.1」が 1.6 と同時期に公開されたとの報道 — [iotdigitaltwinplm](https://iotdigitaltwinplm.com/matter-1-6-1-groupcast-nfc-commissioning-joint-fabric-product-security-1-1-developer-guide-2026/)（単一の二次情報、未検証）
- Matter 1.6.1（2026年9月）：CSAが2026年9月16日に仕様承認、公式SDKは9月25日。1.6 で暫定だった「Groupcast」（グループ制御を共有マルチキャストアドレス＋グループ鍵で行い、照明が順番に点く“パラパラ点灯”を減らす）を正式な推奨方式に。ドアベルチャイムの音量・ミュート制御（任意）を追加。新デバイスタイプは無し — [Matter Alpha](https://www.matteralpha.com/industry-news/matter-1-6-1-finalizes-groupcast-and-adds-chime-sound-controls); [matterhome.io](https://matterhome.io/news/matter-1-6-1-groupcast-chime-controls); [matter-smarthome.de](https://matter-smarthome.de/en/development/matter-1-6-1-arrives-on-the-first-platforms/); [PromptQuorum](https://www.promptquorum.com/smart-home/matter-1-6-explained)
- Groupcast はコントローラー・デバイス・ファームの3者が対応して初めて効く。matter.js 0.18.0 は 1.6.1 を完全実装（Groupcast既定有効）、Home Assistant の Matter Server 1.5.0 ベータは下準備のみで、UIでのネイティブなグループ作成はまだ — [matter-smarthome.de](https://matter-smarthome.de/en/development/matter-1-6-1-arrives-on-the-first-platforms/); [Maison et Domotique](https://www.maison-et-domotique.com/en/174189-home-assistant-shifts-into-high-gear-with-matter-1-6-1-and-matter-js/)

**認証製品の数（CSA統計）**
- CSA公式の最新集計値は見つからなかった。独立サイト MatterCatalog（CSAの公開台帳「Distributed Compliance Ledger」を集計）によると、2026年12月時点で約13,645の認証製品モデル、511社。10月1日以降に1,116モデル増 — [MatterCatalog](https://mattercatalog.com/matter-certified)
- 同サイトの推移：2026年10月ごろ12,615モデル（483社）、11月15日 13,162モデル（498社）— [MatterCatalog統計](https://mattercatalog.com/matter-statistics); [MatterCatalog月次レポート](https://mattercatalog.com/reports)
- 2026年の月別新規認証：1月286、2月412、3月837、4月893、5月388、6月594、7月208、8月569、9月189（別集計では174）、10月483 — [MatterCatalog月次レポート](https://mattercatalog.com/reports)（同サイト内でも9月の数値が食い違う）
- 種類別：照明・電球が5,722モデルで最多、スマートプラグ／コンセント1,512、サーモスタット957 — [MatterCatalog](https://mattercatalog.com/matter-certified)
- 自己申告の対応最高バージョンで最も多いのは Matter 1.4（5,477モデル）— [MatterCatalog](https://mattercatalog.com/matter-versions)

**プラットフォーム対応の遅れ（課題）**
- 2026年6月初旬時点で Matter 1.5 のカメラ機能を出荷した主要コントローラーは Samsung SmartThings のみ。Apple・Google・Amazon はハブでの 1.5 コントローラー対応を表明しつつ未有効化 — [The Gadgeteer](https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/); [Matter Alpha（SmartThingsのカメラ対応）](https://www.matteralpha.com/industry-news/smartthings-announces-Matter-1-5-camera-support-update)
- Amazon：開発者向け資料に「Matter対応Echoは Matter 1.5.1 をサポート」との記載（「October 2026」見出しの下だが、ページのコピーにより日付が異なり時期は不確か）。一方 Amazon はカメラ機能の採用時期は未定と述べたと報道 — [Amazon Developer: What's New in Alexa Smart Home](https://developer.amazon.com/docs/alexaplus/smarthome/whats-new.html); [The Gadgeteer](https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/)
- 2026年初頭時点で SmartThings は Matter 1.5、Apple Home と Alexa は 1.4、Google Home は 1.2 までのデバイスにしか対応していない、との報道（単一の二次情報）— [Gadget Hacks](https://apple.gadgethacks.com/news/matter-apple-home-problems-what-buyers-actually-encounter-in-2026/)
- Apple は新しい Matter 仕様の実装が速くない、との指摘 — [MacRumors](https://www.macrumors.com/2026/06/17/matter-1-6-specification/)

**残るペインポイント（体験上の問題）**
- IKEA の新しい Matter 製品群（2026年）がバグが多く不安定で、Google・Alexa・Apple をまたぐマルチアドミンで多くの問題が出ているとの報道（2026年3月）— [Android Authority](https://www.androidauthority.com/google-home-ikea-suffering-matter-disaster-3645760/)
- Apple Home に登録済みの Eve の Thread デバイスを他プラットフォーム（Homey）へマルチアドミン追加できない事例（2026年1月、ユーザー報告）— [Homey Community](https://community.homey.app/t/matter-multi-admin-failing-homey-pro-mini-apple-home-eve-thread-devices-matter/148956)
- マルチアドミンが「静かに失敗する」典型例：最初の設定時と別のWi-Fiネットワークにいると失敗し得る — [Matter Alpha（解説）](https://www.matteralpha.com/explainer/4-ways-matter-multi-admin-quietly-fails)
- 電池式センサーが複数ファブリックと通信すると低消費電力のスリープに入れず電池がもたない可能性 — [Gadget Hacks](https://apple.gadgethacks.com/news/matter-apple-home-problems-what-buyers-actually-encounter-in-2026/)
- 「メインのコントローラーを1つ決めてそれに絞るべき」という意見（個人ブログ・意見）— [DEV Community](https://dev.to/techpulselab/matter-was-supposed-to-fix-smart-homes-three-years-later-its-a-beautiful-disaster-2dmm)
- メーカー（TP-Link/Tapo）自身が「他プラットフォームへの共有に失敗する場合」のトラブルシュートページを用意している — [Tapo FAQ](https://tapo.com/us/faq/325)
- Matter経由では主要エコシステムのアプリが「コア機能」しか見せず、拡張機能はメーカー独自アプリ側にある例（Aqara FP300、フォーラム投稿）— [SmartThings Community](https://community.smartthings.com/t/new-aqara-fp300-battery-powered-human-presence-sensor-matter-thread-2-yr-battery/295586)

### 用語メモ（初心者向け）
- **Matter（マター）**：メーカーが違っても同じスマートホーム機器を Apple Home・Google Home・Alexa・SmartThings などで使えるようにする共通言語（業界団体 CSA が策定）。家庭内ネットワーク（IP）で動く。
- **コミッショニング／オンボーディング**：新しい機器を自宅のネットワークとアプリに「登録・初期設定」する作業。
- **ファブリック（Fabric）**：1つの管理アプリ（例：Apple Home）が持つ「機器の管理グループ」。
- **マルチアドミン（Multi-Admin）**：1台の照明を Apple Home と Google Home など複数のアプリから同時に操作できる仕組み。家族でスマホの種類が違っても使える。
- **Joint Fabric**（1.6）：複数アプリが別々のグループを持つのではなく、1つのグループを「共同管理」する新方式。
- **WebRTC**：ブラウザのビデオ通話などで使われる標準的な映像・音声のリアルタイム配信技術。
- **Groupcast**：複数の照明に「一斉に」命令を送る方式。部屋の照明がバラバラに点く問題を減らす。

### Inferences
- 仕様（1.5のカメラ、1.6のJoint Fabric/NFC）と、主要プラットフォームの実装の間に半年〜1年以上の時差がある。2026年末時点で米国の一般消費者が実感できる新機能は、主に SmartThings と Home Assistant から先に届いている可能性が高い。
- 認証製品の4割強が照明であることから、Matter の「入り口」は依然としてスマート照明・プラグである。
- 1.4.1 の NFC タップ・トゥ・ペア、1.6 の NFC コミッショニングは、壁スイッチや天井照明など「QRコードが隠れる照明機器」の設定の悩みを直接狙っている。

### Gaps
- CSA 公式の「認証製品数」最新値（プレスリリース等）は今回確認できなかった。MatterCatalog は独立サイトで、数値はスナップショット日により変動。
- Matter 1.5.1 の具体的な変更内容と、CSAの一次資料による日付確認ができていない。
- Apple（iOS/tvOS 27）と Google Home の 2026年12月時点の正式な Matter 対応バージョン（1.5 カメラ対応の有無）は一次資料で確認できなかった。
- 「Product Security 1.1」の内容は単一の二次情報のみ。

---

## Q2. Thread 1.4 の普及状況（Apple / Google / Amazon / SmartThings）と消費者への意味

### Takeaway
Thread 1.4 は「家の中に複数メーカーのボーダールーターがあっても、別々のネットワークに分裂せず1つにまとまる」ための更新で、2026年1月1日から新規ボーダールーター認証は 1.4 のみになった。SmartThings が最も早く、Google は2026年6月に Google TV Streamer で対応、Apple は tvOS 27 で対応（tvOS 26 では見送られたとの報道）、Amazon は確認できる出荷情報なし。消費者にとっては「分断の解消」はまだ途上。

### Cited Findings
- Thread 1.4 仕様と認証プログラムは2024年9月に公開【背景・2024年】— [All About Circuits](https://allaboutcircuits.com/technical-articles/thread-1.4-and-beyond-what-changed-since-matter/)
- Thread 1.3 のボーダールーター認証は2025年末で終了し、2026年1月1日以降は Thread 1.4 のボーダールーター認証申請のみ受付。Thread 1.3 の部品やエンド製品（電球など）は引き続き認証可能 — [Silicon Labs ドキュメント](https://docs.silabs.com/openthread/3.1.0/configuring-openthread-apps-for-thread-1-4/01-including-thread-1-4-features-in-soc-applications); [Silicon Labs AN1499](https://silabs.com/documents/public/application-notes/an1499-configuring-for-thread-1-4.pdf); [All About Circuits](https://allaboutcircuits.com/technical-articles/thread-1.4-and-beyond-what-changed-since-matter/)
- Thread 1.4 ボーダールーターの必須機能：①認証情報共有のための ePSKc（一時的な共有パスコード）、②拡張メッシュ診断、③DHCPv6 プレフィックス委任。TCAT（Bluetooth経由の認証付き設定）は任意 — [Silicon Labs ドキュメント](https://docs.silabs.com/openthread/3.1.0/configuring-openthread-apps-for-thread-1-4/01-including-thread-1-4-features-in-soc-applications); [Espressif ブログ（2026年1月）](https://developer.espressif.com/blog/2026/01/thread-credential-sharing/)
- 認証情報共有により、新しいボーダールーターは競合する別メッシュを作らず既存メッシュに参加する。1.4以前は家庭内に複数の競合メッシュができ得た — [All About Circuits](https://allaboutcircuits.com/technical-articles/thread-1.4-and-beyond-what-changed-since-matter/); [MacRumors](https://www.macrumors.com/2026/06/17/matter-1-6-specification/)
- 移行は即座には起こらず、1.3と1.4が混在する状態がしばらく続く — [Bitdefender](https://www.bitdefender.com/en-us/blog/hotforsecurity/thread-1-4-slow-rollout)
- **Apple**：2025年6月、tvOS 26 開発者ベータで Apple TV のボーダールーターが 1.4 を名乗っていると報道 — [MacRumors（2025年6月）](https://www.macrumors.com/2025/06/13/tvos-26-beta-thread-1-4-support/); [Matter Alpha](https://www.matteralpha.com/news/apple-tv-upgrades-to-thread-1-4-with-tvos-26-beta)。しかし最終版前に削除され、2026年6月の tvOS 27 開発者ベータで改めて登場したとの報道 — [SecNews.gr](https://www.secnews.gr/?p=714559); [T3](https://www.t3.com/home-living/smart-home/apple-and-google-update-streaming-devices-with-thread-1-4-support-heres-what-it-means-for-your-smart-home)。MacRumors は「tvOS 27 で Apple は Thread 1.4 サポートを実装」と記載 — [MacRumors（2026年6月）](https://www.macrumors.com/2026/06/17/matter-1-6-specification/)。tvOS 27 ベータには認証情報共有のユーザー向けUIは無く、HomePod 向けソフトウェア27のベータも当時は無かった — [T3](https://www.t3.com/home-living/smart-home/apple-and-google-update-streaming-devices-with-thread-1-4-support-heres-what-it-means-for-your-smart-home); [SecNews.gr](https://www.secnews.gr/?p=714559)
  - 矛盾：一部ブログは「Apple は tvOS 26（2025年秋）で 1.4 を出荷」と記載 — [HomeGearLab](https://homegearlab.org/blog/thread-border-router)。上記の後続報道と矛盾するため、tvOS 27 での対応とみるのが妥当。
- **Google**：2026年6月10日ごろの Google TV Streamer 更新（ビルド UTTK.260317.003）で Thread 1.4 に対応し、設定画面にQRコード／共有コードで Thread 認証情報を共有する項目が追加。公式リリースノートには当初記載がなく、6月23日の更新版チェンジログで明記 — [9to5Google](https://9to5google.com/2026/06/10/google-tv-streamers-new-update-turns-it-into-a-better-smart-home-device/); [Android Authority](https://androidauthority.com/google-tv-streamer-update-thread-1-4-3676252/)。Nest デバイスにも Thread 1.4 が来たとの報道あり — [Android Authority](https://www.androidauthority.com/p-3696032/)（詳細・対象機種は未確認）
- **Amazon**：Echo は多くが 1.3 のまま。Amazon 広報が「対応機種への Thread 1.4 は来年」と述べたとする報道がある一方、出荷確認は無し。Amazon の開発者文書では20以上の Echo／eero がボーダールーターとして掲載 — 検索要約（[HomeGearLab](https://homegearlab.org/blog/thread-border-router); [Mrs. Technology](https://mrs.technology/matter-over-thread-problems-2026/); [Smartifiers](https://smartifiers.com/articles/thread-border-routers-2026-eero-vs-nest-wifi-pro-vs-unifi-vs-apple-tv/)）。どの記事がどの発言を報じたかは特定できていない。
- **SmartThings**：主要プラットフォームで最初に Thread 1.4 をリリース — [The Gadgeteer](https://the-gadgeteer.com/2026/06/03/matter-1-5-cameras-doorbells-home-security-2026/)。2025年10月1日、Aeotec Smart Home Hub／Hub 2 などが他エコシステムの既存 Thread ネットワークに参加できると発表 — 検索要約（[HomeGearLab](https://homegearlab.org/blog/thread-border-router)）
- 矛盾：2026年12月上旬の Geeky Gadgets ガイドは「Apple・Google・Amazon は Thread 1.4 を未出荷」と記載しており、他の報道と食い違う（古い情報の可能性）— [Geeky Gadgets](https://www.geeky-gadgets.com/thread-border-router-guide/)
- Google は開発者向けに Thread Credentials API（Thread ネットワーク共有用API）を提供 — [Google Home Developers](https://developers.home.google.com/codelabs/thread-sharing-apis)
- Home Assistant でも Thread 1.4 認証情報共有のサポートがコミュニティで議論されている — [GitHub Discussion #1754](https://github.com/orgs/home-assistant/discussions/1754)

### 用語メモ（初心者向け）
- **Thread（スレッド）**：電池で長持ちする小型機器（センサー、電球など）向けの省電力無線。機器同士が中継し合う「メッシュ」を作る。Matter の主な通信手段の1つ。
- **ボーダールーター（Border Router）**：Thread のメッシュと、家の Wi-Fi／インターネットをつなぐ「橋渡し役」。Apple TV、HomePod mini、Nest Hub、一部 Echo、eero ルーターなどが兼ねている。
- **認証情報共有（Credential Sharing）**：新しいボーダールーターが既存の Thread ネットワークの「合鍵」を受け取って参加する仕組み。これが無いとメーカーごとに別々の Thread ネットワークができ、中継が効かず不安定になる（＝フラグメンテーション、分断）。

### Inferences
- 消費者目線では、2026年末時点で「Apple・Google・Amazon の機器を混在させても Thread が1つにまとまる」状態はまだ保証されていない。特に Amazon Echo と HomePod の対応状況が不明確。
- 認証ルール（2026年1月から新規ボーダールーターは1.4必須）により、2026年以降に発売されるルーター／ハブは順次1.4になるため、時間とともに分断は改善する見込み。

### Gaps
- Apple の tvOS 27／HomePod Software 27 正式版（2026年秋）のリリースノートで Thread 1.4 と認証情報共有UIが入ったかは一次資料で未確認。
- Amazon の Thread 1.4 正式対応時期、Google Nest Hub／Nest Wifi Pro 個別の対応状況は未確認。
- Thread Group 公式のプレスリリース本文は取得できなかった。

---

## Q3. Zigbee 4.0（Suzi）と Matter の関係、Z-Wave／Z-Wave Long Range、Wi-Fi（HaLow・センシング）、Bluetooth の現状

### Takeaway
Zigbee は2025年11月に 4.0 と、サブGHz（米国では900MHz帯）版ブランド「Suzi」を発表し、長距離・屋外用途で Z-Wave Long Range と競合する構図になった。ただし Suzi は新しい無線チップが必要で、製品はまだ初期段階。Z-Wave Long Range は2026年1月時点で125の認証製品が市場にあり、米国のセキュリティ／施工業者系で定着。Wi-Fi HaLow は Matter 認証を取得したチップベンダーが出始めた段階、Wi-Fi センシングは照明の「人感センサー化」として実用化が先行。

### Cited Findings

**Zigbee 4.0 / Suzi**
- CSA は2025年11月18日に Zigbee 4.0 と Suzi を発表。Suzi は Zigbee のネットワーク層の上に作られたサブGHzメッシュのブランドで、長距離・低消費電力、大規模・屋外向け — [CSA](https://csa-iot.org/newsroom/the-connectivity-standards-alliance-announces-zigbee-4-0-and-suzi-empowering-the-next-generation-of-secure-interoperable-iot-devices/); [CNX Software](https://www.cnx-software.com/2025/11/19/zigbee-4-0-introduces-suzi-sub-ghz-connectivity-and-security-enhancements/); [Hackster.io](https://www.hackster.io/news/csa-announces-zigbee-4-0-with-new-suzi-sub-gigahertz-long-range-support-3c6f18540c35)
- Zigbee 4.0 は欧州800MHz帯と北米900MHz帯の物理層をサポート。セキュリティ、コミッショニング、効率も改善 — [CSA](https://csa-iot.org/newsroom/the-connectivity-standards-alliance-announces-zigbee-4-0-and-suzi-empowering-the-next-generation-of-secure-interoperable-iot-devices/); [Silicon Labs](https://www.silabs.com/blog/zigbee-4-0-improves-security-commissioning-and-efficiency)
- Zigbee 4.0 の認証プログラムは既に開始、Zigbee 3.0 は少なくとも今後18か月有効（2025年12月15日時点）— [Silicon Labs](https://www.silabs.com/blog/zigbee-4-0-improves-security-commissioning-and-efficiency)
- Zigbee 3.0 と後方互換。ただしサブGHz（Suzi）はファームウェア更新では使えず新しい無線チップが必要。Suzi 機器を使うにはサブGHz対応のコーディネーター（ハブ）が要るとの解説 — [XDA Developers](https://www.xda-developers.com/zigbee-40-abandoned-24-ghz-band-end-smart-home-protocol-war/); [HomeSeer](https://homeseer.com/zigbee-4-0-what-to-expect/)（HomeSeerの記述は著者の解釈）
- Suzi 製品の登場時期は情報源で食い違う：「2026年前半に認証開始見込み」「サブGHzは2026年後半から」— 検索要約（[Highlands Smart Homes](https://highlandssmarthomes.com.au/zigbee-4-0-the-next-generation-of-zigbee/); [XDA Developers](https://www.xda-developers.com/zigbee-40-abandoned-24-ghz-band-end-smart-home-protocol-war/)）
- CEPro は「Zigbee が長距離競争に参入」と位置づけ — [CEPro](https://www.cepro.com/news/zigbee-enters-the-long-range-game-with-4-0-and-suzi-launches/623527)

**Z-Wave / Z-Wave Long Range（ZWLR）**
- CES 2026（2026年1月）で Z-Wave Alliance は、米国とEMEAで30以上のデバイスカテゴリにわたり125のZWLR認証製品が販売中と発表 — [SecurityInfoWatch](https://www.securityinfowatch.com/ces-show/news/55341289/z-wave-products-z-wave-long-range-gains-momentum-as-certified-device-count-hits-125-at-ces-2026); [ABI Research](https://www.abiresearch.com/market-research/insight/7787399-z-waves-long-range-technology-gains-moment)
- ZWLR はメッシュではなくスター型（ハブと機器が直接通信）。1ネットワークあたりのノード数は「最大1,000」「最大4,000」と情報源で食い違う。ZWLR には800シリーズチップ対応のコントローラーが必要 — 検索要約（[Wikipedia: Z-Wave](https://en.wikipedia.org/wiki/Z-Wave); [Smart Home Field Guide](https://smarthomefieldguide.com/blog/zigbee-vs-zwave-vs-matter-2026/)）
- Silicon Labs の Z-Wave SDK は 7.24.3（2026年2月18日）、8.0.2（2026年5月4日）とリリースが継続。8.0.2 では ZWLR の送信出力アルゴリズムを端末ごとに独立して制御するよう改良 — [Silicon Labs SDK 8.0.2 リリースノート](https://docs.silabs.com/z-wave/8.0.2/sisdk-zwave-release-notes/)
- 「Zigbee機器は Z-Wave 相当品より40〜60%安い」「2,000平方フィート程度の家ではZWLRの到達距離の優位は無意味」との意見（ブログの意見）— [Smart Home Field Guide](https://smarthomefieldguide.com/blog/zigbee-vs-zwave-vs-matter-2026/)

**Wi-Fi HaLow / Wi-Fi センシング**
- Morse Micro が Wi-Fi HaLow ベンダーとして初めて Matter 認証を取得したと報道 — [Wi-Fi NOW](https://wifinowglobal.com/news-and-blog/matter-prepares-for-iot-device-explosion-ai-at-the-edge-with-first-wi-fi-halow-certification-by-morse-micro/)
- Morse Micro MM8108 を載せた Quectel FGH200M モジュールはサブ1GHz（850〜950MHz）で最大約1km、最大8,191台のIoT機器を扱える（2026年3月）— [CNX Software](https://www.cnx-software.com/2026/03/04/upgraded-fgh200m-wi-fi-halow-module-features-morse-micro-mm8108-soc-handles-up-to-8191-iot-devices/)
- Wi-Fi センシングは既存のWi-Fi電波の揺らぎから動き検知・ペットや扇風機の除外・位置推定などを行う技術で、IEEE 802.11bf として標準化（サブ7GHz帯と60GHz帯）— [Wikipedia: WiFi Sensing](https://en.wikipedia.org/wiki/WiFi_Sensing); [arXiv: IEEE 802.11bf 概説](https://arxiv.org/pdf/2207.04859)
- スマート電球が専用ハードなしで電波の揺らぎを使って人感センサーになりつつある（2025年10月）— [Hackaday](https://hackaday.com/2025/10/07/smart-bulbs-are-turning-into-motion-sensors)（これらのベンダー機能が 802.11bf 準拠かは未確認）

**Bluetooth**
- Bluetooth の「Channel Sounding」は位相ベース測距（PBR）と往復時間（RTT）を組み合わせ、機器間の安全で精密な距離測定を可能にする — [Bluetooth SIG](https://www.bluetooth.com/learn-about-bluetooth/feature-enhancements/channel-sounding/); [Bluetooth SIG ブログ](https://bluetooth.com/blog/bluetooth-channel-sounding-will-expand-the-market-presence-of-distance-awareness)
- スマートホームの在室検知への応用は初期段階で、勢いはスマホ・資産追跡が中心。双方の機器が対応する必要があり、BLEチップの更新が必要な場合がある — 検索要約（[Bluetooth SIG ブログ](https://bluetooth.com/blog/exploring-bluetooth-channel-sounding-near-term-and-emerging-use-cases)）
- Matter 1.6 の NFC コミッショニングは「Bluetoothなし」での設定を可能にする（＝従来は BLE が主な設定手段）— [iot01](https://iot01.com/signals/matter-1-6-release)

### 用語メモ（初心者向け）
- **Zigbee（ジグビー）**：Philips Hue や IKEA などが長年使ってきた省電力メッシュ無線。ハブ（ブリッジ）が必要。Matter とは「競合」というより、ハブが Zigbee 機器を Matter 側に橋渡しする（Matter ブリッジ）形で共存している。
- **サブGHz（900MHz帯）**：2.4GHz帯より低い周波数。壁を通りやすく遠くまで届くが、通信速度は遅い。庭、ガレージ、離れなど向き。
- **Z-Wave／Z-Wave Long Range**：米国のホームセキュリティや施工業者向けで普及してきた無線規格。Long Range 版は数百メートル級の距離をハブと直接つなぐ。
- **Wi-Fi HaLow（802.11ah）**：サブ1GHzを使う長距離・低消費電力のWi-Fi。
- **Wi-Fi センシング**：Wi-Fi 電波の乱れから「人が動いた」ことを検知する技術。カメラ不要でプライバシー的に有利とされる。

### Inferences
- 米国の一般家庭向け照明では、2.4GHz帯の Thread／Zigbee／Wi-Fi が主流のまま。Suzi（Zigbee サブGHz）と ZWLR の競争は、庭・ガレージ・郊外の広い敷地など「長距離」用途に限られる見込み。
- Zigbee は「Matter に置き換えられる」のではなく、Hue のような既存エコシステムの内部プロトコルとして残り、Matter ブリッジ経由で他エコシステムとつながる二層構造が続くと考えられる（推論）。

### Gaps
- Suzi 認証製品の実際の発売・米国での入手状況は未確認。
- ZWLR の2026年末時点の認証製品数（1月の125以降）は見つからなかった。
- Matter over Wi-Fi HaLow の具体的な米国向け消費者製品は見つからなかった。
- Bluetooth Channel Sounding を使った市販のスマートホーム在室検知製品は見つからなかった。

---

## Q4. 照明技術のトレンド：調色・サーカディアン照明、高演色、Wi-Fi/RFモーション検知（Hue MotionAware）、mmWave在室センサー、Li-Fi、PoE照明、省エネ規制（DOE／白熱電球規制）

### Takeaway
2025〜2026年の照明で最も新しい流れは「電球そのものがセンサーになる」こと：Philips Hue は Bridge Pro と MotionAware で照明間の電波の揺らぎから動きを検知し、在室検知への拡張も予告。在室検知では60GHz mmWave レーダー＋PIR を組み合わせた Matter 対応センサー（Aqara FP300、約50ドル）が普及価格帯に。Li-Fi は標準（802.11bb、2023年）はあるが家庭用製品は確認できず。規制面では、一般照明用ランプに45ルーメン/ワットの最低効率基準（＝事実上の白熱電球禁止）が引き続き有効で、2028年7月にはさらに厳しい基準が予定されている。

### Cited Findings

**RFモーション検知（Hue MotionAware）**
- Hue の公式製品ページは Bridge Pro の機能として「無線周波数（RF）センシング＝MotionAware」を挙げ、既存の Hue ライトを人感センサーとして使えると説明 — [Philips Hue: Bridge Pro](https://www.philips-hue.com/en-us/p/hue-bridge-pro/046677582111)
- MotionAware は Hue ランプと Bridge Pro の間の無線ネットワークの揺らぎを測定する。体温ではなく電波の乱れを見るため、動きが必要で、照度は測れない。ペットなどで誤検知し得る — 検索要約（[Hueblog](https://hueblog.com/2025/12/01/next-step-for-hue-motionaware-presence-detection/); [Basic Tutorials](https://basic-tutorials.com/news/philips-hue-motionaware-more-than-just-motion-detection-the-future-of-intelligent-lighting-control/)）
- Bridge Pro が必須（旧ブリッジV2は処理能力不足）。1部屋に3台（または3〜4台）以上のHue機器が必要で、配置も効果に影響。Bridge Pro 1台あたり最大4つのモーションエリア — 検索要約（[Slashdot](https://hardware.slashdot.org/story/25/09/04/2138217/philips-hue-plans-to-make-all-your-lights-motion-sensors); [Hueblog](https://hueblog.com/2025/12/01/next-step-for-hue-motionaware-presence-detection/)）
- Bridge Pro は150台超の電球に対応（発売前リーク報道）— [TechRadar](https://www.techradar.com/home/smart-lights/leaked-philips-hue-hub-can-support-over-150-bulbs-and-turn-them-into-motion-sensors)
- 2025年12月、MotionAware の次段階として「在室検知（presence detection）」への拡張が報じられた — [Hueblog](https://hueblog.com/2025/12/01/next-step-for-hue-motionaware-presence-detection/); [Notebookcheck](https://www.notebookcheck.net/Philips-Hue-MotionAware-may-evolve-beyond-motion-detection-without-additional-hardware.1175309.0.html)
- 「MotionAware は有料サブスクリプションが必要」という主張はSlickdealsのコメントのみで、公式確認できず（未検証）— [Slickdeals](https://slickdeals.net/f/18581935-philips-hue-bridge-pro-98-99)

**mmWave 在室センサー**
- Aqara FP300（2025年11月発売）：PIR（赤外線）と60GHz mmWave レーダーを組み合わせ、動いている人も静止している人も検知。Zigbee（ハブ必要）／Thread（ボーダールーター必要）／Matter 対応、約50ドル、電池式 — [MacRumors](https://www.macrumors.com/2025/11/12/aqara-fp-300-presence-sensor/); [BGR レビュー](https://bgr.com/2052862/aqara-fp300-review)
- FP300 は上位機FP2ほど高度ではなく、複数人検知・睡眠トラッキング・転倒検知は無し — [BGR レビュー](https://bgr.com/2052862/aqara-fp300-review)
- 後継の Aqara FP400 は CES 2026 で発表され、転倒検知などを予定 — [ifun.de](https://www.ifun.de/aqara-fp400-neuer-matter-sensor-erkennt-personen-positionen-und-stuerze-besser-279123/)。Home Assistant の Matter Server が FP400 に対応したとの報道 — [Matter Alpha](https://www.matteralpha.com/industry-news/home-assistant-s-matter-server-adds-matter-1-6-1-camera-talkback-ikea-aqara-fp400-support)

**調色（Tunable White）・サーカディアン・高演色**
- Nanoleaf Smart Multicolor Ceiling Light（2026年6月、79.99ドル）：2700K〜6500Kの調色、Wi-Fi／Bluetooth／Matter over Wi-Fi 対応 — [MacRumors](https://macrumors.com/2026/06/30/nanoleaf-smart-ceiling-light/); [CSA 製品ページ](https://csa-iot.org/csa_product/nanoleaf-smart-multicolor-ceiling-light/)
- Hue は「日中の照明を体内リズム（サーカディアンリズム）に合わせると気分・活力・睡眠に良い」と訴求（企業のマーケティング文言であり独立した科学的根拠ではない）— [Philips Hue: Wellbeing](https://www.philips-hue.com/en-us/explore-hue/propositions/wellbeing)
- Apple HomeKit の「Adaptive Lighting（適応照明）」は時間帯に応じて白色の色温度を自動調整【背景・2024年以前】— [iMore](https://www.imore.com/best-accessories-with-homekit-adaptive-lighting)
- 高演色（CRI）について：TP-Link Tapo L535E が CRI>90 とする低信頼サイトの記載のみ。Hue・Nanoleaf の CRI 値は確認できず — [SaveDelete](https://savedelete.com/article/smart-lighting/)（低信頼）

**Li-Fi**
- 光通信 Li-Fi の標準 IEEE 802.11bb は2023年に承認（近赤外光、10Mbps〜9.6Gbps想定）【2023年の情報】— [Tom's Hardware](https://www.tomshardware.com/news/li-fi-standard-released); [IEEE Spectrum](https://spectrum.ieee.org/lifi-standards)
- 光は壁を通らないため、家庭では部屋ごとに Li-Fi ランプが必要。消費者向け製品の発売日を示したメーカーは無いとの報道 — [Windows Central](https://www.windowscentral.com/accessories/networking/li-fi-could-make-your-next-router-as-fast-as-light); [Tom's Hardware](https://www.tomshardware.com/news/li-fi-standard-released)

**省エネ規制（DOE・白熱電球）**
- DOE は2022年5月、一般照明用ランプ（GSL）に45ルーメン/ワットの最低効率基準を定める最終規則を公表【2022年】— [Federal Register](https://www.federalregister.gov/documents/2022/05/09/2022-09477/energy-conservation-program-energy-conservation-standards-for-general-service-lamps)
- 段階的執行を経て完全執行段階に到達。完全執行開始日は「2023年7月」「2023年8月1日」と情報源で異なる — [DOE 文書](https://www.energy.gov/sites/default/files/2025-01/gsl-tp-fr.pdf); [Regency Supply](https://insights.regencysupply.com/new-federal-restrictions-on-lighting-products)
- 45 lm/W 基準は2026年時点でも有効。法律（バックストップ条項）に書かれているため、議会が法改正しない限り DOE が単に執行をやめることはできない、という解説 — [Liora Light](https://liora-light.com/blogs/news/doe-process-rule-2026-lighting-efficiency-standards); [FedLaws](https://fedlaws.org/are-incandescent-bulbs-still-banned-in-the-us/)
- DOE の2024年4月の最終規則により、2028年7月25日から基準がおよそ120 lm/W 程度へ大幅に引き上げられる（新規製造／輸入への適用範囲の説明は情報源で不一致）— [DOE 最終規則](https://www.energy.gov/sites/default/files/2024-04/gsl-fr-newd.pdf); [National Law Review](https://natlawreview.com/article/us-department-energy-finalizes-rules-to-impose-stringent-efficiency-standard-most)
- 対象外：家電用（オーブン）、赤外線、カラー、ブラックライト、植物育成、船舶用など — [Lightbulb Stores](https://lightbulbstores.com/blogs/news/incandescent-bulb-ban-2026)（販売店ブログ）
- GSL を DOE 基準から外す法案 H.R. 1568 や、DOE の照明基準プロセス規則の見直し提案があるが、成立・最終化は確認できず — [Liora Light](https://liora-light.com/blogs/news/doe-process-rule-2026-lighting-efficiency-standards); [FedLaws](https://fedlaws.org/federal-light-bulb-efficiency-standards-45-lumens-per-watt/)

### 用語メモ（初心者向け）
- **調色（Tunable White）**：電球色（オレンジっぽい2700K）から昼光色（青白い6500K）まで白の色合いを変えられる機能。
- **サーカディアン照明**：朝は青白く明るく、夜は暖色で暗くするなど、体内時計（サーカディアンリズム）に合わせて自動で光を変える考え方。
- **CRI（演色評価数）**：照らした物の色がどれだけ自然に見えるかの指標。100が太陽光相当、90以上が「高演色」。
- **mmWave（ミリ波）レーダー在室センサー**：微弱な電波で、じっと座っている人の呼吸程度の動きまで検知できるセンサー。従来の赤外線（PIR）人感センサーは「動き」しか分からず、静止すると消灯してしまう弱点があった。
- **lm/W（ルーメン毎ワット）**：電気1ワットあたりの明るさ。白熱電球は約15 lm/W 程度、LEDは80〜100超（一般知識）。45 lm/W 基準により一般的な白熱電球は事実上販売できない。

### Inferences
- 「電球が人感センサーを兼ねる」（Hue MotionAware、Wi-Fiセンシング）と「静止も分かるmmWave」は、照明の自動化を「スイッチ操作の置き換え」から「人がいれば勝手につく・いなければ消える」へ進める技術的な土台になっている。
- 米国では白熱電球が規制で市場から消え、LEDが前提になったことで、照明は「交換時にスマート化しやすい」状況にある。2028年の約120 lm/W 基準は、さらに安価な低効率LEDを淘汰する可能性がある（推論）。

### Gaps
- PoE（LANケーブル給電）照明の米国住宅向け動向について、信頼できる2025〜2026年の情報源は見つからなかった。
- Hue／Nanoleaf など主要スマート電球の CRI 値、サーカディアン照明の健康効果に関する独立した科学的エビデンスは今回未調査。
- 2025〜2026年に DOE が照明基準の緩和・延期を最終決定したかどうかは確認できなかった（提案段階の情報のみ）。
- MotionAware の有料化の有無は未確認。

---

## Q5. 米国のセキュリティ／プライバシー表示と規制：US Cyber Trust Mark、FCCの対外規制（Covered List・試験所）、TP-Link、州プライバシー法

### Takeaway
FCCのIoTセキュリティ認証ラベル「U.S. Cyber Trust Mark」は、運営の中心だった UL Solutions が中国との関係を問題視されて2025年12月に撤退し、2026年4月に ioXt Alliance が後任に。2026年10月に技術基準が公開され、FCC委員の Olivia Trusty が展開責任者に任命されたが、2026年12月時点でラベル付き製品は店頭にまだ無いとみられる（「今後1年以内に」との見通し）。並行して FCC は外国製の家庭用ルーターを2026年3月に「Covered List」に追加して新機種の認可を事実上停止、中国系試験所の排除も進めており、スマートホーム機器のサプライチェーン規制が強まっている。

### Cited Findings

**U.S. Cyber Trust Mark の経緯**
- 2024年12月、FCC は UL Solutions を Lead Administrator（運営の中心機関）に選定（DA 24-1214）【2024年】— [FCC DA 24-1214](https://docs.fcc.gov/public/attachments/DA-24-1214A1.pdf)
- UL Solutions は2025年12月19日付で Lead Administrator を退任。FCC の Brendan Carr 委員長が同社の中国との関係を懸念し、「中国共産党による妨害の裏口になり得る」と述べたことが背景 — [MeriTalk](https://www.meritalk.com/articles/ul-solutions-withdraws-as-lead-administrator-for-fccs-cyber-trust-mark-program/); [Cybernews](https://cybernews.com/news/us-cyber-trust-mark-lead-ul-solutions-steps-down/); [BankInfoSecurity](https://www.bankinfosecurity.com/fcc-loses-lead-support-for-biden-era-iot-security-labeling-a-30455); [VitalLaw](https://www.vitallaw.com/news/fcc-cyber-trust-mark-program-loses-lead-administrator/cspd01b2d84251c5754e49aea4bfa61b6ce40d)
- FCC は新しい Lead Administrator の申請受付を2026年1月7日〜28日に実施 — [Global Policy Watch（Covington）](https://www.globalpolicywatch.com/2026/01/fcc-opens-application-window-for-new-cyber-trust-mark-program-lead-administrator/); [FCC DA 26-75](https://docs.fcc.gov/public/attachments/DA-26-75A1.txt); FCC はプログラム継続の姿勢を示した — [Cybersecurity Dive](https://www.cybersecuritydive.com/news/fcc-cyber-trust-mark-new-lead-administrator/817437/)
- 非営利団体 ioXt Alliance が2026年4月13日付で新 Lead Administrator に — [FCC: U.S. Cyber Trust Mark](https://www.fcc.gov/CyberTrustMark)（検索結果の抜粋。ページ本文は取得不可）
- ioXt Alliance は2026年10月26日に技術基準と試験手順を公表。FCC は10月27日、ラベルのデザインと市販後監視（post-market surveillance）について意見募集の公告（DA 26-1162）を出した。意見締切は2026年12月23日／2027年1月7日との報道（FCC一次資料で未確認）— [Secure by Design Handbook](https://www.securebydesignhandbook.com/blog/2026/10/27/fcc-cyber-trust-mark-renewal-surveillance); [SC World](https://www.scworld.com/brief/fcc-commissioner-outlines-timeline-for-u-s-cyber-trust-mark-rollout)
- 2026年10月28日、Carr 委員長は Olivia Trusty 委員がプログラムの展開・実施を主導すると発表（Trusty は Lead Administrator ではない）。役割は公共安全・国土安全保障局や管理機関との調整、ラベルを消費者に分かりやすくすること — [FCC DOC-426240](https://docs.fcc.gov/public/attachments/DOC-426240A1.pdf); [Light Reading](https://www.lightreading.com/regulatory-politics/trusty-to-lead-deployment-of-us-cyber-trust-mark-program); [MLex](https://www.mlex.com/mlex/data-privacy-security/articles/2543425)
- Trusty 委員は「今後1年以内に」ラベル付き製品が店頭やオンラインに並ぶことを期待していると述べた — [SC World](https://www.scworld.com/brief/fcc-commissioner-outlines-timeline-for-u-s-cyber-trust-mark-rollout)
- 連邦政府調達：米政府に販売されるIoT製品は2027年1月4日までに Cyber Trust Mark が必要、との記載（二次情報。根拠となる2025年1月の大統領令がその後の大統領令改正で維持されたかは未確認）— 検索要約（[Safeguard](https://safeguard.sh/resources/blog/us-cyber-trust-mark-what-it-is-and-where-it-stands); [LANPDT](https://lanpdt.com/us-cyber-trust-mark-2026-iot-prototype/)）

**FCC Covered List（安全保障上のリスク機器リスト）と外国製ルーター**
- 2025年12月、FCC はほとんどのドローン（無人航空機システム）と重要部品を Covered List に追加 — [Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/04/united-states-fcc-adds-foreign-made-routers-to-covered-list)
- 2026年3月23日（一部報道は24日）、FCC は「外国で製造された全ての消費者向けルーター」を Covered List に追加（国防総省（DoW）または国土安全保障省（DHS）の承認を得たものを除く）。対象は敵対国に限らず全ての外国製。新規のFCC無線機器認証が受けられなくなるが、既存の認証は有効なまま（既に売られているモデルは販売継続可）— [Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/04/united-states-fcc-adds-foreign-made-routers-to-covered-list); [Wiley](https://www.wiley.law/alert-FCC-Adds-Foreign-Produced-Consumer-Grade-Routers-to-Covered-List); [Tom's Hardware](https://www.tomshardware.com/networking/routers/fcc-bans-import-of-new-consumer-routers-not-made-in-the-us-over-security-threat-agency-says-foreign-made-devices-pose-unacceptable-risk-to-us-persons); [CEPro](https://www.cepro.com/news/u-s-fcc-effectively-bans-the-import-of-new-foreign-made-routers/625953/); [FDD](https://www.fdd.org/policy-brief/2026/03/25/fcc-ban-on-foreign-produced-routers-targets-chinese-firms-tied-to-cybersecurity-risks/)
- DoW／DHS による「条件付き承認」で除外が認められる。例：Starlink ルーターは2026年6月1日〜2027年11月22日の承認 — [Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/04/united-states-fcc-adds-foreign-made-routers-to-covered-list); [FCC Covered List](https://www.fcc.gov/supplychain/coveredlist)
- Asus、eero（Amazon）、Netgear は条件付き承認を取得した一方、TP-Link の申請は保留中。TP-Link の新しい Wi-Fi 8 ルーターは輸入・販売できない状態 — [TechRadar](https://techradar.com/pro/asus-routers-can-now-be-sold-in-the-us-but-its-bad-news-for-tp-link); [GadgetReview](https://www.gadgetreview.com/asus-just-cleared-the-u-s-router-ban-tp-link-didnt); [GadgetReview（Wi-Fi 8）](https://www.gadgetreview.com/?p=432031)
- その後、外国製パワーインバーターや高度ロボット機器も Covered List に追加されたとの検索要約あり（日付・詳細未確認）。スマートホーム機器（照明・センサー等）そのものの追加を示す情報は見つからなかった — 検索要約（[FCC Covered List](https://www.fcc.gov/supplychain/coveredlist)）
- 「外国製ルーターにソフトウェア更新の期限が設けられた」とする報道見出しあり（内容未確認）— [BGR](https://bgr.com/2138030/foreign-routers-fcc-software-update-expiration-date)

**TP-Link**
- 2025年10月、商務省が TP-Link 製品の販売禁止を提案し、6以上の連邦省庁が支持と報道（匿名情報源）。TP-Link は否定 — [Washington Post](https://www.washingtonpost.com/technology/2025/10/30/tp-link-proposed-ban-commerce-department/); [Tom's Hardware](https://www.tomshardware.com/networking/routers/tp-link-routers-face-potential-u-s-ban-over-alleged-china-related-national-security-concerns-company-vigorously-disputes-department-of-commerces-findings); [Krebs on Security](https://krebsonsecurity.com/2025/11/drilling-down-on-uncle-sams-proposed-tp-link-ban/)
- TP-Link は2026年4月にFCC職員と面会し、カリフォルニア州アーバイン本社の TP-Link Systems Inc. は米国企業だと主張。テキサス州が2026年初めに同社を提訴。商務省の調査は継続中とされ、2026年中の最終決定は確認できず — 検索要約（[BGR](https://bgr.com/2133539/are-tp-link-routers-still-safe-use-fcc-ban/); [TechRadar](https://techradar.com/pro/asus-routers-can-now-be-sold-in-the-us-but-its-bad-news-for-tp-link)）

**試験所（"Bad Labs"）規制**
- 2025年5月、FCC は外国敵対国が所有・支配する試験所・認証機関（TCB）の認定を禁止する規則を採択 — [RCR Wireless](https://rcrwireless.com/20250523/policy/bad-labs-devices); [Perkins Coie](https://perkinscoie.com/insights/update/fcc-plugs-national-security-gaps-targeting-bad-labs)
- 2025年9月から認定取り消しを開始。2025年後半時点で23の試験所に対し認定取消／拒否（別の情報源は32と記載、時点の違いとみられる）— [Cooley](https://www.cooley.com/news/insight/2025/2025-11-05-fcc-acts-in-campaign-against-bad-equipment-test-labs)
- FCC職員の推計では電子機器の約75%が中国国内の試験所で試験されている。新規則により「非相互承認経済圏」にある試験所・TCB・認定機関の認定を2028年12月1日から禁止（中国が米国試験所を相互承認する合意をしない限り）— [Steptoe](https://www.steptoe.com/en/news-publications/6g-a-step-beyond-blog/fcc-adopts-geographic-limits-on-equipment-testing-bans-chinese-labs-beginning-december-2028.html); [Wiley](https://www.wiley.law/alert-FCC-Further-Restricts-Foreign-Participation-in-Equipment-Authorization-Program-Seeks-Comment-on-Additional-Bad-Labs-Safeguards)
- 2026年6月、試験報告書のデータを他の報告書からコピーしていたことを認めた中国・東莞の SLG-CPC Test Laboratory に対し措置 — 検索要約（FCC 文書群 [DOC-421311](https://docs.fcc.gov/public/attachments/DOC-421311A1.pdf) 等、どの文書か特定できず）

**州のプライバシー法**
- 2026年1月1日、インディアナ州・ケンタッキー州・ロードアイランド州の包括的消費者プライバシー法が施行され、包括的州プライバシー法を持つ州は19州に。州司法長官が執行、罰金は1違反あたり最大7,500ドル（IN・KY）／10,000ドル（RI）、是正猶予期間は IN・KY が30日、RI は無し — [IAPP](https://iapp.org/news/a/new-year-new-rules-us-state-privacy-requirements-coming-online-as-2026-begins); [Hunton](https://www.hunton.com/privacy-and-cybersecurity-law-blog/new-u-s-state-privacy-social-media-and-ai-laws-take-effect-in-january-2026.html); [Koley Jessen](https://www.koleyjessen.com/insights/publications/new-state-privacy-laws-effective-january-1-2026-indiana-kentucky-and-rhode-island); [TrustArc](https://trustarc.com/resource/new-in-2026-state-privacy-laws-in-indiana-kentucky-and-rhode-island/)
- これらの法律にスマートホーム機器固有の規定は確認できず、事業者規模（消費者数・データ販売収入）の閾値で適用が決まる — 同上

### 用語メモ（初心者向け）
- **U.S. Cyber Trust Mark**：FCCの任意参加のIoTセキュリティ認証ラベル。基準（初期パスワードの強制変更不要な仕組み、ソフト更新の提供など）を満たした製品に盾型ロゴとQRコードを付け、QRコードからサポート期間などを確認できる設計（2024年の制度設計に基づく背景知識。今回は一次資料を再取得できず）。省エネの「Energy Star」のセキュリティ版のようなもの。
- **Lead Administrator**：ラベル申請の受付・認証機関の取りまとめを行うFCCの委託先。
- **Covered List（カバードリスト）**：米国の通信網に安全保障上のリスクがあるとFCCが指定した機器・サービスのリスト。載ると新しい機種の電波認証（FCC ID）が取れず、実質的に新製品を米国で販売できない。
- **TCB／試験所**：機器が電波ルールに合っているかを試験・認証する民間機関。

### Inferences
- 2026年12月時点で、米国の消費者が店頭で Cyber Trust Mark 付きのスマート電球・カメラを見かける可能性は低い（Trusty 委員の「今後1年」という見通しから推測）。2027年がラベル実装の本格年になる見込み。
- 外国製ルーターの Covered List 入りは、Thread ボーダールーターや Matter の HRAP（ルーター一体型）の新機種投入にも影響し得る（例：TP-Link の新ルーター）。照明やセンサー自体は今のところ対象外だが、規制の範囲が拡大傾向にある点は注意が必要（推論）。
- 試験所規制（2028年12月）は、中国で試験・製造される安価なスマート照明の認証コストや発売スケジュールに影響する可能性がある（推論）。

### Gaps
- FCC Cyber Trust Mark ページ本文（ネットワーク制限で取得不可）からの確認、DA 26-1162 の意見締切日の一次確認ができていない。
- 実際に Cyber Trust Mark ラベルを取得・表示した製品が2026年12月時点で存在するかは確認できなかった。
- 連邦調達の2027年1月4日期限の現在の法的有効性は未確認。
- TP-Link に対する商務省の最終判断、TP-Link 条件付き承認申請の結果（2026年後半）は未確認。
- スマートホーム機器（照明・カメラ等）が Covered List の対象に含まれる具体的な動きは見つからなかった。
- 消費者向けIoT機器に特化した州法（例：カリフォルニア州の IoT セキュリティ法 SB-327 などの最新動向）は今回未調査。

---

## Q6. ローカル制御 vs クラウド：Matter によるローカル制御と、Home Assistant などオープンソースの役割

### Takeaway
Matter はクラウドを経由せず家庭内ネットワークで機器同士が直接やりとりする設計で、ネット障害時やメーカーのサーバー終了時にも動き続けやすい。この「ローカル・ファースト」を最も徹底しているのがオープンソースの Home Assistant（世界200万超の稼働、利用者の89%が選択理由に「ローカル制御」）で、Matter 新仕様への対応も大手より速い。ただし Matter 経由ではメーカー独自機能が使えない場合が多く、クラウド依存は完全には消えていない。

### Cited Findings
- Matter は IP ベースで動作する（家庭内LANでの通信を基本とする）— [Wikipedia: Matter (standard)](https://en.wikipedia.org/wiki/Matter_(standard))
- Home Assistant は世界で200万超のアクティブインストールに到達（2025年4月発表、2024年末ベース）— [Home Assistant ブログ](https://home-assistant.io/blog/2025/04/16/state-of-the-open-home-recap/)。Open Home Foundation の2025年年次報告（2026年6月公表）も200万超を記載 — [Open Home Foundation 年次報告](https://www.openhomefoundation.org/assets/documents/annual-report-2025-11-jun-2026.pdf)
- 8,616人の利用者調査で、Home Assistant を選んだ最大の理由は「ローカル制御」（89.3%）— [Open Home Foundation](https://openhomefoundation.org/blog/home-assistant-survey-dataset/)（検索要約）
- 非営利の Open Home Foundation が Home Assistant を所有し、Nabu Casa のサブスクリプション収益と公式ハードウェア販売が開発資金 — [Open Home Foundation 年次報告](https://www.openhomefoundation.org/assets/documents/annual-report-2025-11-jun-2026.pdf)
- Home Assistant と Open Home Foundation の Matter Server は2025年に CSA 認証を取得。2026年6月、Matter Server をオープンソースのTypeScript実装「matter.js」ベースに作り直し、Matter 1.5.1 をサポート — [Home Assistant ブログ（2026年6月23日）](https://home-assistant.io/blog/2026/06/23/the-matter-upgrade-youve-been-waiting-for)
- その後 Home Assistant の Matter Server は Matter 1.6.1、カメラの双方向音声（トークバック）、IKEA ハードウェア、Aqara FP400 に対応したと報道 — [Matter Alpha](https://www.matteralpha.com/industry-news/home-assistant-s-matter-server-adds-matter-1-6-1-camera-talkback-ikea-aqara-fp400-support); [Maison et Domotique](https://www.maison-et-domotique.com/en/174189-home-assistant-shifts-into-high-gear-with-matter-1-6-1-and-matter-js/)
- コミュニティ主導のスマートホーム機器データベースが2026年7月23日にパブリックプレビュー — 検索要約（[Open Home Foundation 年次報告](https://www.openhomefoundation.org/assets/documents/annual-report-2025-11-jun-2026.pdf)）
- 最新リリースは Home Assistant 2026.12（2026年12月2日）— [Home Assistant 2026.12](https://www.home-assistant.io/blog/2026/12/02/release-202612/)
- GitHub は Home Assistant を「ローカル・ファーストの反乱」を率いる存在として紹介（2025年12月）— [Slashdot（GitHub Blog 紹介）](https://news.slashdot.org/story/25/12/07/1955259)
- 「Matter 機器でもメーカーのクラウドや独自アプリが必要なものがあり、ローカル制御の利点が損なわれる」という懸念（コミュニティの意見）— [Home Assistant Community](https://community.home-assistant.io/t/the-matter-upgrade-you-ve-been-waiting-for/1014865)
- 実例：Aqara FP300 は Matter（Thread）モードでは主要エコシステムのアプリにコアのセンサーデータしか出ず、追加機能は Aqara 独自プラットフォーム側 — [SmartThings Community](https://community.smartthings.com/t/new-aqara-fp300-battery-powered-human-presence-sensor-matter-thread-2-yr-battery/295586)
- Matter/Thread の実環境での設定・安定性問題の観察報告（Home Assistant フォーラム）— [Home Assistant Community](https://community.home-assistant.io/t/matter-thread-onboarding-and-stability-issues-observations-from-real-world-home-network-environments/1015504)

### 用語メモ（初心者向け）
- **ローカル制御**：スマホ → メーカーのクラウド（インターネット上のサーバー）→ 照明、ではなく、家の中のハブやスマホから直接照明に命令する方式。反応が速く、ネット障害やメーカーのサービス終了の影響を受けにくく、データが外に出にくい。
- **Home Assistant**：自宅の小型コンピューター（Raspberry Pi や専用機「Home Assistant Green」など）で動かす無料・オープンソースのスマートホーム管理ソフト。メーカーを問わず数千種類の機器をまとめて自動化できる。上級者向けだが年々簡単になっている。

### Inferences
- Matter は「ローカル制御を標準装備にした」点で、クラウド依存だった2010年代のスマート照明からの大きな転換。ただし高度な機能（RF人感検知、mmWaveの詳細設定など）はメーカー独自アプリ・クラウドに残る「二層構造」になっている。
- Home Assistant は大手プラットフォームより速く新 Matter 仕様（1.5.1、1.6.1）を取り込んでおり、「新機能を早く試したい」「クラウドに依存したくない」米国ユーザーの受け皿になっている。

### Gaps
- Home Assistant の2026年時点の最新インストール数（200万以降）や米国内の比率は見つからなかった。
- 主要4プラットフォーム（Apple/Google/Amazon/SmartThings）が Matter 機器をどの程度ローカルで制御しているか（クラウド経由処理の有無）を比較した信頼できる資料は見つからなかった。

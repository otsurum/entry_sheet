# ABEMA リサーチメモ（2026-10-29）

## ユーザーの選考メモ（Googleドキュメント）
- 見られるポイント: iOSとの関わり、チーム開発をどう進めてきたか
- エンジニア面接: インターン経歴、チーム開発の経験・実績、Webに携わった話、Swift・宣言的フレームワークを人に説明できるか、課題発見と解決（今ならどうするか）、結論ファースト
- 人事: チームで1か月以上取り組んだ経験（主体性=自分で考えてチームのために行動、継続性=大変だったこととその乗り越え方）
- 内定者インターンで別の技術領域を触る可能性あり

## 固有名詞・事実
1. ABEMA iOS の段階的な技術刷新（Akio Yasui、2025-03-03 公開）
   - 事実: 新プロジェクトを作り、UIKitからSwiftUI・Swift Concurrencyへ画面単位で段階的に移行。Feature Flagで新旧画面を切替。SPMへ依存を移行、Swift 6対応、社内向けConcurrency Playground・ガイド整備
   - 出典: https://speakerdeck.com/akkyie/abema-ios-technology-upgrade
   - 結べる素材: iPad→iPhone対応（既存コードの設計を読んでからView構造を再設計）、NovelAssistEditorのSPM3パッケージ分割、勉強会登壇（学びを共有）
2. ABEMA Live（CA.swift #19、2024-04-15、小幡十矛）
   - 事実: 2024年1月リリースのグローバル向けライブ配信アプリ。フルSwiftUI＋TCA＋KMP。TCA選定理由に「チーム内で書き方がそろいやすい」
   - 出典: https://speakerdeck.com/tomu28/shao-shu-timudetiao-mu-swiftui-tca-kmpwoyong-ita-xin-gui-dong-hua-pei-xin-apuri-abema-live-nokai-fa-nituite
   - 結べる素材: 燈でのTCA開発、NovelAssistEditorでTCAパターンを定型化
3. SwiftUI移行のインプレッション計測基盤（Koki Hirokawa） https://speakerdeck.com/kokihirokawa/swiftuiyi-xing-notamenoinpuretusiyontoratukinguji-pan-nogou-zhu （本文未確認・参考）
- 注意: speakerdeck.com/dazy の TCA リアーキテクチャは Ameba の話で ABEMA ではない。使わない。
- インターン名（CA Tech JOB 等）は検索で確認できず。本文では「本インターン」で通す。

## 求める人物像（選考メモから）
- iOSとの関わり → iOS約3年、TCA/SwiftUI、iPhone対応
- チーム開発の進め方 → PR分割・デモ動画でレビュー待ちを減らした（iOSチーム3〜4名）
- 主体性 → 自分で考えてチームのために動く

## 追記（2026-10-29、Q2用）
4. ABEMAのアニメ事業（CyberAgent Way、2024-01-04）
   - 事実: アニメ専門チャンネルは6つ。最新作に加え過去作や一挙放送。独占・先行放送が多い。「【推しの子】」単独最速配信に合わせた特別番組と特設ショップ。視聴者数・コメント数ランキング上位にアニメ作品
   - 出典: https://www.cyberagent.co.jp/way/list/detail/id=29731
   - 結べる素材: 配信予定に合わせた開発・運用への関心、受託中心でリリース後の運用経験が少ないこと
5. ABEMA 動画再生クライアント設計（五藤佑典、2023-06-29）
   - 事実: Streaming Clientチームが再生品質とUXエンジニアリングを担当。開局当初は各クライアントチームが再生機能を個別開発し知見がサイロ化→専任チーム化。再生機能をサブシステム化しSwift/Kotlin/TypeScript/C#でインターフェースを統一
   - 出典: https://speakerdeck.com/ygoto3/abema-playback-client-architecture
   - 結べる素材: mecapで家族に「動作に時間がかかる」と言われた経験（体験の質）

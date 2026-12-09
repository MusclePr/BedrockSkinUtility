---
description: Minecraft/Fabric の新しい安定版に BedrockSkinUtility を更新し、ビルドを確認する
---

# Minecraft バージョンアップ手順

BedrockSkinUtility を、新しい Minecraft 安定版に対応させてください。調査、開発環境の更新、ソース修正、バージョン番号更新、ビルドとビルドエラー修正まで行います。ゲームやサーバーの起動、実プレイでの検証・デバッグは行わず、ユーザーに委ねてください。

## 進め方

1. **作業状態を確認する**
   - `git status` と関連ファイルを確認し、ユーザーの未コミット変更を保持する。既存の変更を破棄・上書きしない。
   - `gradle.properties`、`gradle/wrapper/gradle-wrapper.properties`、`build.gradle`、`settings.gradle`、`.github/workflows/build.yml`、`src/main/resources/fabric.mod.json`、ソース、Mixin 設定を確認する。
   - 現在の Minecraft・Fabric・Java・mod の各バージョンと、既存のプロジェクト規則を記録する。

2. **公式情報を調査する**
   - 実行時点の日付を確認し、Minecraft 公式の [version manifest](https://launchermeta.mojang.com/mc/game/version_manifest_v2.json) の `latest.release` と公式リリース情報で最新の**安定版**を特定する。スナップショットやプレリリースは、ユーザーが明示的に希望していない限り対象にしない。
   - [Fabric blog](https://fabricmc.net/blog/) の最新記事と対象 Minecraft バージョンの記事を調べ、対応状況、破壊的変更、削除・置換された API、推奨ツールチェーンを確認する。
   - [Fabric develop](https://fabricmc.net/develop/) の Versions 情報から、対象バージョンの設定値を確認する。必要に応じてページ上の動的表示も確認する。
   - `minecraft_version`、Fabric Loader、Fabric API、Loom、Gradle、必要な Java バージョン、マッピング（対象の場合）を、値と出典 URL とともに整理する。ブログの移行情報と develop の値が食い違う場合は、公式の対象バージョン向け最新情報を優先し、解決できなければ推測せず報告する。
   - Fabric が対象の最新安定版をまだサポートしていない、または必要な依存関係・ツールチェーンの公式値が確認できない場合は、古い版へ黙って切り替えたり値を推測したりせず、そこで停止して不足情報を報告する。

3. **開発環境・バージョン設定を更新する**
   - `gradle.properties` の既存プロパティを使って Minecraft、Loader、Loom、Fabric API の値を更新する。develop にない値を作らず、対象バージョンで不要な古いプロパティ（例: 使われなくなったマッピング設定）を追加しない。
   - Fabric blog が示す Gradle バージョンに合わせて Gradle Wrapper を更新する。まず `./gradlew wrapper --gradle-version <version> --distribution-type bin` を使い、Wrapper の設定・関連ファイルを確認する。CI でも wrapper validation が通る状態を保つ。
   - 新しい Minecraft/Fabric が要求する Java 版を公式情報とビルド要件で確認し、`build.gradle` の Java compile/source/target 設定と `.github/workflows/build.yml` の JDK を一致させる。利用可能な JDK がない場合は、許可されたプロジェクト環境内で準備できる範囲に留め、システム全体への無断インストールはしない。
   - `mod_version` は既存の `-SNAPSHOT` 形式を必ず保ち、末尾のパッチ番号を 1 増やす。たとえば `1.7.7-SNAPSHOT` は `1.7.8-SNAPSHOT` にする。Minecraft のバージョン番号を mod_version に流用しない。
   - `fabric.mod.json` の Minecraft / Loader の依存条件を、新しい対象バージョンと採用した Loader に合わせて更新する。既存の互換性ポリシーを維持し、根拠なく上限や広い互換範囲を宣言しない。

4. **ソースコードを移行する**
   - Fabric blog の移行情報を手がかりに、対象バージョンで変更・削除された Minecraft/Fabric API と、現在のソースで実際に使用している箇所を対応づける。
   - コンパイルエラーや必要な API 変更を小さく修正し、既存のクライアント専用の動作、Mixin、設定、プラグインメッセージの意味を保つ。エラーを隠すための無効化、広い例外捕捉、根拠のない型キャストで通さない。
   - エラーが依存関係・Gradle・Java・ソースのどの層にあるかを切り分け、根本原因を直す。ビルドが通るまで関連修正を続ける。

5. **ビルドで確認する**
   - 利用可能な JDK を確認し、まず `./gradlew build` を実行する（Windows 環境では `.\gradlew.bat build`）。失敗した場合はログの原因に対応して修正し、再度ビルドする。
   - 既存テストがあれば実行する。ビルド成功後は、生成物が期待する mod_version を含むことも確認する。
   - ゲーム、クライアント、サーバーを起動せず、実行・実プレイ・ランタイムデバッグはしない。これらの確認事項はユーザー向けに明記する。

## 完了報告

日本語で簡潔に次を報告してください。

- 調査日、選定した Minecraft バージョン、および Fabric 公式情報の URL
- 更新した Minecraft / Loader / API / Loom / Gradle / Java / mod の各バージョン
- 主な API・ソース移行内容
- 実行したビルド・テストと結果。ビルドできなかった場合は具体的な理由と未解決点
- ゲーム内で未検証であり、ユーザーによる実行・デバッグが必要なこと

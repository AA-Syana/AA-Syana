# Hello, I'm Kodai! 👋

## About Me

大学で情報技術を学んでいる学生です。

プログラミングやシステム開発について学びながら、
Webアプリケーションやゲームの開発に取り組んでいます

以前はプログラミングスクールで講師のアルバイトをしていました。

現在はバックエンド開発に興味があります。

## Tech Stack

### Programming Languages
- Python 
- C#
- Java
- TypeScript

### Frameworks / Development Tools
- React
- Node.js
- Unity
- Docker
- Visual Studio Code

### Version Control
- Git
- GitHub

## Projects

### 1. Unity 3D Game Development

**Development Style:** Team Development

UnityとC#を使用した3Dゲームのチーム開発プロジェクトです。

6人チームのリーダー兼メインプログラマーとして、ゲームシステムの設計から主要なプログラムの実装まで担当しました。

開発情報
**Engine:** Unity
**Language:** C#
**Teame:** 6人
**Role:** リーダー/メインプログラマー

主な担当
-ゲームシステム全体の設計・実装
-structを活用した盤面情報の管理
-盤面情報の基づくコマの移動判定・処理
-チームの進行管理

技術的ポイント
ゲームロジックとUnity上の表示処理を分離し、盤面の状態をC#のデータとして管理する設計を採用しました。
また、将来的なAI機能の導入を想定し、盤面情報をプログラムから直接参照・分析できる構成を意識しました。

### 2. AI　Yukkuri Studio

**Development Style:** Individual Development
**Stattus:** In Progress

React、TypeScript、Pythonを使用して個人開発している、AIを活用した動画編集支援Webアプリケーションです。

元動画とシナリオ（台本）を入力することで、AIがセリフの感情を解析し、キャラクターの音声・立ち絵・字幕を自動配置します。ブラウザ上で各要素を編集し、MP4形式で書き出すことができます。

Development Information
-Frontend: React / TypeScript / Vite
-Backend: Python / FastAPI
-Database: PostgreSQL / SQLAlchemy / Alembic
-Video Processing: FFmpeg / Pillow
-AI Integration: MiniMax / OpenAI / Anthropic Claude
-Infrastructure: Docker / S3 Compatible Storage

Main Features & Responsibilities
-ユーザー認証・プロジェクト管理
-キャラクターのライブラリ管理
-台本の入力・感情解析
-AIによる音声・立ち絵の生成
-タイムラインを利用した動画編集
-音声・画像・字幕の個別編集
-Undo / Redo・部分再生成
-FFmpegを利用したMP4書き出し

Technical Highlights
1. AIプロバイダーの分離
音声生成・画像生成・台本解析の各AI機能をプロバイダー層として分離しました。モックと実際のAIサービスを切り替えられる構成にすることで、外部サービスへの依存を抑え、拡張性を確保しています。

2. 非同期ジョブ管理
動画生成などの時間がかかる処理をジョブとして管理する仕組みを実装しました。データベースを利用したジョブキューとワーカー構成により、動画処理をAPIのリクエスト処理から分離しています。

3. 動画合成処理の最適化
立ち絵と字幕の表示状態が変化するタイミングで透明PNGを生成し、FFmpegで元動画に重ね合わせる方式を採用しました。セリフ数が増加してもFFmpegのコマンドが過度に長くならないよう工夫しています。

4. データ管理とセキュリティ
ユーザーごとにデータを分離し、APIで所有者チェックを実施する設計にしました。また、キャラクターをプロジェクトに追加する際はコピー方式を採用し、元のライブラリに依存しないデータ管理を実現しています。

### 3. CO2 Sensor Monitoring Application

**Development Style:** Individual Development

ReactとTypeScriptを使用したCO2センサーのデータ監視Webアプリケーション。

- センサーデータの受信・管理
- データのグラフ・テーブル表示
- CO2濃度に応じた警告機能
- Pythonによるセンサーデータ取得処理との連携
- AIを活用した開発支援

## Interests

- Backend Development
- Web Application Development
- Database Design
- System Architecture
- VR / XR Technology
- Entertainment Technology

## Currently Learning

- Backend Development
- API Development
- Database Design
- Docker



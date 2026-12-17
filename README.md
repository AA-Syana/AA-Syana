# Hello, I'm Kodai! 👋

## About Me

大学で情報技術を学んでいる学生です。

プログラミングやシステム開発について学びながら、Webアプリケーションやゲームの開発に取り組んでいます。

以前はプログラミングスクールで講師のアルバイトをしていました。

現在はバックエンド開発に興味があり、API開発やデータベース設計、システムアーキテクチャについて学んでいます。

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

---

## Projects

### 1. Unity 3D Game Development

UnityとC#を使用した、チェスとカードゲームを組み合わせた3Dゲームのチーム開発プロジェクトです。

#### Project Overview

| Item | Details |
|---|---|
| Development Style | Team Development |
| Development Period | 6 Months |
| Development Time | Approximately 60 Hours |
| Team Size | 6 Members |
| Role | Team Leader / Main Programmer |
| Engine | Unity |
| Language | C# |

#### Responsibilities
- ゲームシステム全体の設計・実装
- `struct` を活用した盤面情報の管理
- 盤面情報に基づくコマの移動判定・処理
- ゲームロジックの設計・開発
- チームの進行管理

#### Technical Highlights

**1. Game Logic and UI Separation**

ゲームロジックとUnity上の表示処理を分離し、盤面の状態をC#のデータとして管理する設計を採用しました。

**2. Extensible Architecture**

将来的なAI機能の導入を想定し、盤面情報をプログラムから直接参照・分析できる構成を意識しました。

---

### 2. AI Yukkuri Studio

React、TypeScript、Pythonを使用した、AIによる動画編集支援Webアプリケーションの個人開発プロジェクトです。

元動画とシナリオ（台本）を入力することで、AIがセリフの感情を解析し、キャラクターの音声・立ち絵・字幕を自動配置します。

ブラウザ上で各要素を編集し、MP4形式で書き出すことができます。

#### Project Overview

| Item | Details |
|---|---|
| Development Style | Individual Development |
| Development Time | Approximately 10 Hours |
| Team Size | 1 Member |
| Role | Full-Stack Developer |
| AI Assistance | Used AI Coding Tools |
| Status | In Progress |

#### Technologies

| Category | Technology |
|---|---|
| Frontend | React / TypeScript / Vite |
| Backend | Python / FastAPI |
| Database | PostgreSQL / SQLAlchemy / Alembic |
| Video Processing | FFmpeg / Pillow |
| AI Integration | MiniMax / OpenAI / Anthropic Claude |
| Infrastructure | Docker / S3 Compatible Storage |

#### Main Features
- ユーザー認証・プロジェクト管理
- キャラクターライブラリ管理
- 台本の入力・感情解析
- AIによる音声・立ち絵の生成
- タイムラインを利用した動画編集
- 音声・画像・字幕の個別編集
- Undo / Redo・部分再生成
- FFmpegを利用したMP4書き出し

#### Responsibilities
- Webアプリケーション全体の設計・開発
- フロントエンド・バックエンドの実装
- データベース設計・データ管理
- AIサービスとのAPI連携
- 動画生成・合成処理の実装
- ユーザー認証・データアクセス制御

#### Technical Highlights

**1. AI Provider Architecture**

音声生成・画像生成・台本解析の各AI機能をプロバイダー層として分離しました。

モックと実際のAIサービスを切り替えられる構成にすることで、外部サービスへの依存を抑え、拡張性と保守性を確保しています。

**2. Asynchronous Job Management**

動画生成などの時間がかかる処理をジョブとして管理する仕組みを実装しました。

データベースを利用したジョブキューとワーカー構成により、動画処理をAPIのリクエスト処理から分離しています。

**3. Video Processing Optimization**

立ち絵と字幕の表示状態が変化するタイミングで透明PNGを生成し、FFmpegで元動画に重ね合わせる方式を採用しました。

セリフ数が増加してもFFmpegのコマンドが過度に長くならないよう工夫しています。

**4. Data Management & Security**

ユーザーごとにデータを分離し、APIで所有者チェックを実施する設計にしました。

また、キャラクターをプロジェクトに追加する際はコピー方式を採用し、元のライブラリに依存しないデータ管理を実現しています。

---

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

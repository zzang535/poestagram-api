<div align="center">

# Poestagram API

**Poestagram のバックエンド REST API**<br>
REST API server for Poestagram<br>
Poestagram 백엔드 REST API

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.11-3776AB?logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2-D71F00?logo=sqlalchemy&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?logo=amazons3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

[日本語](#日本語) · [English](#english) · [한국어](#한국어)

</div>

---

## 日本語

### 概要

Path of Exile プレイヤー向けコミュニティ [Poestagram](https://github.com/zzang535/poestagram) のバックエンドです。会員登録・フィード・いいね・コメント・画像/動画アップロードを REST API で提供します。

- **期間**: 2025年3月 ～ 2026年1月
- **担当**: 個人開発。API設計・DB設計・メディア処理・デプロイ
- **リポジトリ**: バックエンド(本リポジトリ)・フロントエンド [poestagram](https://github.com/zzang535/poestagram)

### 主な機能

| 機能 | 内容 |
|---|---|
| 認証 | メール・ユーザー名の重複確認、メール認証コード、会員登録、ログイン(JWT)、パスワード再設定 |
| フィード | 投稿の作成・取得・削除、いいね、コメント、ユーザー別フィード |
| コメント | コメントの削除、コメントへのいいね |
| ユーザー | プロフィール画像・ユーザー名・自己紹介の変更 |
| ファイル | 画像・動画の複数アップロード(S3) |
| SEO | サイトマップ用にユーザー・投稿一覧を返す軽量API |

### 技術的なポイント

**1. スマートフォン動画の回転を正しく扱うメディア処理**<br>
スマートフォンで撮った動画は回転情報がメタデータに入るため、そのままでは縦横が逆になります。ffprobe で Display Matrix と rotate タグを読み、90°・270° のときは幅と高さを入れ替えます。画像は EXIF の向きを反映します。フロントエンドは正しい縦横比でレイアウトできます。

**2. 動画サムネイルの自動生成**<br>
アップロード時に moviepy で動画からフレームを抽出してサムネイルを作り、元ファイルと一緒に S3 に保存して CloudFront で配信します。フィードは動画を読み込む前にサムネイルを表示できます。

**3. いいね数を一度のクエリで取得するフィード**<br>
フィード一覧で投稿ごとにいいね数を数えると N+1 クエリになります。相関サブクエリでいいね数を同じクエリにまとめ、ログイン時だけ自分のいいね状態を付けます。offset・limit でページングします。

**4. マイグレーションと自動デプロイ**<br>
Alembic でスキーマ変更を23回バージョン管理しています。main への push で GitHub Actions が Docker イメージをビルドし、SSH でサーバーのコンテナを入れ替えます。

### 技術スタック

| 領域 | スタック |
|---|---|
| フレームワーク | FastAPI · Pydantic 2 · Uvicorn |
| DB | MySQL · SQLAlchemy 2 · Alembic |
| 認証 | JWT (python-jose) · bcrypt (passlib) · メール認証(SMTP) |
| メディア | Pillow · moviepy · ffmpeg / ffprobe |
| インフラ | AWS S3 · CloudFront · Docker · GitHub Actions |

### アーキテクチャ

```mermaid
flowchart LR
  F[Next.js<br>poestagram] -->|REST + JWT| A[FastAPI]
  A --> D[(MySQL)]
  A -->|ffprobe, moviepy| M[Media processing]
  M -->|original, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  A -->|verification code| E[SMTP]
  G[GitHub Actions] -->|Docker image, SSH| A
```

### ローカル実行

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # DB, JWT, S3, SMTP
alembic upgrade head
uvicorn main:app --reload   # http://localhost:8000/docs
```

---

## English

### Overview

Backend for [Poestagram](https://github.com/zzang535/poestagram), a community for Path of Exile players. It provides sign-up, feeds, likes, comments and image/video upload as a REST API.

- **Period**: March 2025 – January 2026
- **Role**: Personal project. API design, database design, media processing and deployment
- **Repositories**: Backend (this repo) · Frontend [poestagram](https://github.com/zzang535/poestagram)

### Key Features

| Feature | Description |
|---|---|
| Auth | Email and username availability check, email verification code, sign-up, login (JWT), password reset |
| Feed | Create, read and delete posts, likes, comments, per-user feeds |
| Comments | Delete comments, like comments |
| Users | Update profile image, username and bio |
| Files | Multi-file image and video upload (S3) |
| SEO | Lightweight endpoints that list users and posts for the sitemap |

### Technical Highlights

**1. Media processing that handles smartphone video rotation**<br>
Videos shot on phones store rotation in metadata, so width and height come out swapped. The API reads the Display Matrix and rotate tag with ffprobe and swaps the dimensions for 90° and 270°. Images respect EXIF orientation. The frontend can lay out media with the correct aspect ratio.

**2. Automatic video thumbnails**<br>
On upload, moviepy extracts a frame to create a thumbnail, which is stored on S3 with the original and served through CloudFront. The feed can show a thumbnail before the video loads.

**3. Feed with like counts in a single query**<br>
Counting likes per post in a feed list causes N+1 queries. A correlated subquery folds the like count into the same query, and the user's own like state is added only when logged in. Pagination uses offset and limit.

**4. Migrations and automated deployment**<br>
Schema changes are versioned with Alembic (23 migrations). A push to main makes GitHub Actions build a Docker image and swap the container on the server over SSH.

### Tech Stack

| Area | Stack |
|---|---|
| Framework | FastAPI · Pydantic 2 · Uvicorn |
| Database | MySQL · SQLAlchemy 2 · Alembic |
| Auth | JWT (python-jose) · bcrypt (passlib) · email verification (SMTP) |
| Media | Pillow · moviepy · ffmpeg / ffprobe |
| Infra | AWS S3 · CloudFront · Docker · GitHub Actions |

### Architecture

```mermaid
flowchart LR
  F[Next.js<br>poestagram] -->|REST + JWT| A[FastAPI]
  A --> D[(MySQL)]
  A -->|ffprobe, moviepy| M[Media processing]
  M -->|original, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  A -->|verification code| E[SMTP]
  G[GitHub Actions] -->|Docker image, SSH| A
```

### Getting Started

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # DB, JWT, S3, SMTP
alembic upgrade head
uvicorn main:app --reload   # http://localhost:8000/docs
```

---

## 한국어

### 개요

Path of Exile 플레이어 커뮤니티 [Poestagram](https://github.com/zzang535/poestagram)의 백엔드입니다. 회원가입 · 피드 · 좋아요 · 댓글 · 이미지/영상 업로드를 REST API로 제공합니다.

- **기간**: 2025년 3월 ~ 2026년 1월
- **역할**: 개인 프로젝트. API 설계 · DB 설계 · 미디어 처리 · 배포
- **저장소**: 백엔드(이 저장소) · 프런트엔드 [poestagram](https://github.com/zzang535/poestagram)

### 주요 기능

| 기능 | 내용 |
|---|---|
| 인증 | 이메일 · 사용자 이름 중복 확인, 이메일 인증 코드, 회원가입, 로그인(JWT), 비밀번호 재설정 |
| 피드 | 게시물 작성 · 조회 · 삭제, 좋아요, 댓글, 사용자별 피드 |
| 댓글 | 댓글 삭제, 댓글 좋아요 |
| 사용자 | 프로필 이미지 · 사용자 이름 · 소개 변경 |
| 파일 | 이미지 · 영상 여러 개 업로드(S3) |
| SEO | 사이트맵용 사용자 · 게시물 목록을 돌려주는 가벼운 API |

### 기술 포인트

**1. 스마트폰 영상 회전을 바르게 다루는 미디어 처리**<br>
스마트폰으로 찍은 영상은 회전 정보가 메타데이터에 들어 있어 그대로 읽으면 가로세로가 뒤바뀝니다. ffprobe로 Display Matrix와 rotate 태그를 읽어 90° · 270°이면 너비와 높이를 바꿉니다. 이미지는 EXIF 방향을 반영합니다. 프런트엔드가 올바른 비율로 화면을 배치할 수 있습니다.

**2. 영상 썸네일 자동 생성**<br>
업로드할 때 moviepy로 영상에서 프레임을 뽑아 썸네일을 만들고, 원본과 함께 S3에 저장해 CloudFront로 내보냅니다. 피드가 영상을 불러오기 전에 썸네일을 보여 줄 수 있습니다.

**3. 좋아요 수를 한 번의 쿼리로 가져오는 피드**<br>
피드 목록에서 게시물마다 좋아요 수를 세면 N+1 쿼리가 됩니다. 상관 서브쿼리로 좋아요 수를 같은 쿼리에 넣고, 로그인했을 때만 내 좋아요 여부를 붙입니다. offset · limit으로 페이지를 나눕니다.

**4. 마이그레이션과 자동 배포**<br>
Alembic으로 스키마 변경 23회를 버전별로 관리합니다. main에 push하면 GitHub Actions가 Docker 이미지를 만들고 SSH로 서버의 컨테이너를 교체합니다.

### 기술 스택

| 영역 | 스택 |
|---|---|
| 프레임워크 | FastAPI · Pydantic 2 · Uvicorn |
| DB | MySQL · SQLAlchemy 2 · Alembic |
| 인증 | JWT (python-jose) · bcrypt (passlib) · 이메일 인증(SMTP) |
| 미디어 | Pillow · moviepy · ffmpeg / ffprobe |
| 인프라 | AWS S3 · CloudFront · Docker · GitHub Actions |

### 구성도

```mermaid
flowchart LR
  F[Next.js<br>poestagram] -->|REST + JWT| A[FastAPI]
  A --> D[(MySQL)]
  A -->|ffprobe, moviepy| M[Media processing]
  M -->|original, thumbnail| S[(AWS S3)]
  S --> C[CloudFront]
  A -->|verification code| E[SMTP]
  G[GitHub Actions] -->|Docker image, SSH| A
```

### 로컬 실행

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # DB, JWT, S3, SMTP
alembic upgrade head
uvicorn main:app --reload   # http://localhost:8000/docs
```

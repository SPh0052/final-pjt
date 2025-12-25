# 🎬 Into Film  
## AI 기반 영화 촬영지 투어 & 추천 서비스

> 영화 속으로 들어가다  
> AI가 설계하는 맞춤형 영화 촬영지 여행 서비스

---

## 1. 프로젝트 개요

### 1.1 목표 서비스
**Into Film**은 영화 촬영지를 중심으로 사용자의 취향과 여행 성향을 분석하여  
AI가 자동으로 여행 코스를 생성해주는 영화 특화 투어 서비스이다.

- 영화 → 촬영지 → 여행 코스까지 한 번에 제공
- 사용자 취향 기반 영화 추천
- 영화 팬을 위한 커뮤니티 기능 제공

---

### 1.2 실제 구현 범위
- 영화 목록 및 상세 페이지
- 촬영지 상세 페이지
- AI 투어 생성 및 저장 기능
- 영화 추천 시스템
- 리뷰 / 즐겨찾기 / 마이페이지
- 외부 API 연동

---

## 2. 팀원 정보 및 역할 분담

| 이름 | 역할 | 담당 업무 |
|---|---|---|
| **황인후** | Frontend | UI/UX 구현, AI 투어 페이지, 사용자 흐름 설계 |
| **박근영** | Backend | Django API, DB 모델링, 추천 알고리즘, 데이터 처리 |

---

## 3. Git 활용 전략 (NF01)

### 3.1 Branch 운영 원칙

Gitflow를 참고하여 다음과 같은 브랜치 전략을 사용하였다.

master : 최종 제출 및 배포 브랜치
develop : 통합 개발 브랜치
feature/* : 기능 단위 개발
hotfix/* : 긴급 수정

yaml
코드 복사

#### 실제 사용된 브랜치 예시
- feature/ai_tour
- feature/mypage
- feature/location_detail_ui
- hotfix/movies
- hotfix/locations

---

### 3.2 Commit 메시지 규칙

커밋 메시지는 변경 목적이 명확히 드러나도록 작성하였다.

예시:
feat: ai tour 제작
fix: ai course url 경로 오류 수정
refactor: 마이페이지 구조 수정
docs: gitignore 및 fixtures 정리

yaml
코드 복사

- 기능 단위로 커밋
- 하나의 커밋에는 하나의 목적만 포함

---

### 3.3 개발 중 문제 상황 및 해결

#### DB 파일 충돌 문제
- 원인: `db.sqlite3` 파일이 Git에 포함됨
- 해결:
  - `.gitignore`에 DB 파일 추가
  - fixture 기반 데이터 공유 방식으로 전환

#### 브랜치 병합 충돌
- Pull Request 기반 병합
- 충돌 발생 시 `prefer ours` 전략 사용
- Verified Merge Request 활용

---

### 3.4 Git 커밋 내역 검증

- 총 커밋 수: **51 commits**
- 기여자 수: **5 contributors**
- 다수의 PR 기반 병합 기록 확인

#### 커밋 히스토리 캡처
/docs/images/git_commits_1.png
/docs/images/git_commits_2.png
/docs/images/git_commits_3.png
/docs/images/git_commits_4.png

yaml
코드 복사

---

## 4. API Key 관리 (NF02)

### 4.1 Django 환경
- `python-dotenv` 패키지 사용
- API Key는 `.env` 파일에서 관리
- Git 저장소에 노출되지 않도록 `.gitignore` 처리

```python
from dotenv import load_dotenv
import os

load_dotenv()

TMDB_API_KEY = os.getenv("TMDB_API_KEY")
TOUR_API_KEY = os.getenv("TOUR_API_KEY")
4.2 Frontend 환경
환경 변수 파일 사용

민감 정보는 버전 관리 대상에서 제외

5. 영화 데이터 확보 (NF03)
5.1 데이터 수집 소스
TMDB API : 영화 기본 정보

KOBIS API : 관객 수 정보

TourAPI : 촬영지 및 관광 정보

5.2 데이터 구성
영화 데이터 50개 이상 확보

영화 / 촬영지 / 리뷰 데이터 포함

Django fixture(.json) 형태로 제공

bash
코드 복사
python manage.py dumpdata movies locations reviews > fixtures/dev.json
5.3 데이터 표준화
API별 상이한 필드 구조를 통합

실제 서비스에 필요한 속성만 선별

영화 제목, 장르, 개봉년도

촬영지 좌표 (lat, lng)

이미지 URL

5.4 데이터 이용 조건
TMDB: 비상업적 사용 가능

TourAPI: 공공 데이터 이용 규정 준수

6. RESTful 설계 원칙 (NF05)
6.1 페이지 URL 설계
URL	설명
/movies/	영화 목록
/movies/<id>/	영화 상세
/locations/<id>/	촬영지 상세
/ai/	AI 투어 생성
/mypage/	마이페이지

6.2 API 설계
Method	URL	설명
GET	/api/movies/	영화 목록 조회
POST	/api/ai-tour/	AI 투어 생성
POST	/api/reviews/	리뷰 작성
DELETE	/api/favorites/<id>/	즐겨찾기 삭제

HTTP Method와 데이터 변경 목적 일치

Status Code로 서버 처리 결과 명확히 표현

7. 영화 추천 시스템 (F01)
추천 동작 방식
영화 상세 페이지 진입 시 추천

AI 투어 생성 완료 후 추천

사용자 선호 장르 기반 추천

추천 알고리즘 설명
diff
코드 복사
최종 점수 =
(장르 일치도 × 0.4)
+ (사용자 평점 × 0.3)
+ (날씨 보정 × 0.2)
+ (인기 지수 × 0.1)
8. 외부 API 활용 (F02)
TMDB API : 영화 정보 제공

TourAPI : 촬영지 및 관광 정보

Kakao Maps API : 지도 및 위치 시각화

Weather API : 날씨 기반 추천 보정

9. 영화 커뮤니티 기능 (F03, NF04)
구현 기능
리뷰 작성 / 수정 / 삭제

즐겨찾기

마이페이지

AI 투어 저장 및 조회

페이지 구성
최소 5개 이상의 URL 및 페이지 구성 완료

10. 데이터베이스 모델링 (ERD)
ERD 구조 설명
pgsql
코드 복사
User
 ├─ Review
 ├─ FavoriteMovie
 └─ AITour

Movie
 ├─ Review
 └─ FavoriteMovie

Location
 ├─ Review
 └─ AITourLocation

AITour
 └─ AITourLocation
User ↔ Movie : 즐겨찾기 관계

Movie ↔ Location : 촬영지 연결

AITour : 다수의 촬영지를 하나의 투어로 관리

11. 생성형 AI 활용 내역
AI 투어 코스 생성 로직 설계

추천 알고리즘 가중치 설계

사용자 경험 흐름 및 문구 설계 보조

12. 회고
어려웠던 점
Git 협업 중 충돌 관리

API 데이터 구조 통합

추천 알고리즘 설계

배운 점
협업을 위한 Git 전략의 중요성

RESTful 설계 원칙의 실제 적용

추천 시스템의 구조적 이해
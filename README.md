
<div align="center">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=0:082D55,100:258BC4&height=180&text=ALL-BLUE&fontSize=65&fontColor=FFFFFF&fontAlignY=35&desc=Smart%20Marina%20Platform&descAlignY=60&descSize=20" />
</div>

<div align="center">

# 🌊 all-blue | 스마트 마리나 플랫폼

**실시간 해양 데이터와 AI를 활용한 안전한 항해 및 입항 지원 서비스**

<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white">
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white">

</div>

## 📌 Project Overview

all-blue는 실시간 해양 데이터와 AI를 활용하여 안전한 항해와 입항을 지원하는 다국어 스마트 마리나 플랫폼입니다.

국내 마리나를 이용하는 외국인 선장들의 정보 접근성 문제를 해결하기 위해 개발하였으며, 마리나 정보, 실시간 선박 위치, 기상 및 해류 정보, 지능형 항로 안내 기능을 제공합니다.

| 구분 | 내용 |
| --- | --- |
| 프로젝트명 | all-blue |
| 프로젝트 유형 | 소프트웨어공학 졸업작품 |
| 개발 기간 | 2026.03.03 ~ 2026.06.28 |
| 개발 인원 | 2인 팀 프로젝트 |
| 담당 역할 (정윤석) | Backend & DevOps |
| 전체 기여도 (정윤석) | 50% |


## 🛠️ Tech Stacks

### Frontend

<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB">
<img src="https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white">
<img src="https://img.shields.io/badge/i18next-26A69A?style=for-the-badge&logo=i18next&logoColor=white">
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge&logoColor=white">

### Backend

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white">
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white">

### Database

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white">
<img src="https://img.shields.io/badge/PostGIS-336791?style=for-the-badge&logoColor=white">

### AI & Data Processing

<img src="https://img.shields.io/badge/OpenAI%20API-343541?style=for-the-badge&logo=openai&logoColor=white">
<img src="https://img.shields.io/badge/WebSocket-4353FF?style=for-the-badge&logoColor=white">
<img src="https://img.shields.io/badge/node--cron-339933?style=for-the-badge&logo=node.js&logoColor=white">

### Infrastructure

<img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logoColor=white">
<img src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white">

### Collaboration

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">




## 🏗️ System Architecture

<div align="center">
    <img src="./docs/images/architecture.png" width="850" alt="System Architecture">
</div>

실시간 선박 데이터와 공공 해양·기상 데이터를 수집하고,
백엔드 서버에서 데이터를 가공하여 사용자에게 제공하는 구조입니다.

### Backend & Data Processing

- Node.js 및 Express 기반 백엔드 API 서버 구축
- WebSocket 기반 실시간 AIS 선박 데이터 수신
- 인메모리 캐시를 활용한 최신 선박 위치 데이터 관리
- node-cron 기반 10분 주기의 공공 해양·기상 데이터 수집
- Bulk Upsert를 활용한 데이터베이스 일괄 적재 및 갱신

### Database

- Supabase(PostgreSQL) 기반 데이터 관리
- PostGIS 및 RPC를 활용한 공간 데이터 연산

### AI & RAG

- 데이터베이스 및 캐시 기반 해양 정보 조회
- OpenAI API와 관측 데이터를 연동한 RAG 기반 해양 챗봇

### Frontend

- React 기반 사용자 인터페이스
- Leaflet 기반 지도 및 해양 데이터 시각화
- i18n 기반 다국어 지원
- Recharts 기반 데이터 시각화

### Infrastructure

- Microsoft Azure 기반 백엔드 서버 호스팅
- PM2를 활용한 Node.js 서버 프로세스 관리





## ⚓ Key Features

<table>
    <tr>
        <td width="50%" align="center">
            <img src="./docs/images/filter.png" width="400" alt="전국 마리나 검색 및 필터">
        </td>
        <td width="50%" align="center">
            <img src="./docs/images/LiveAis.png" width="400" alt="실시간 AIS 선박 스트리밍">
        </td>
    </tr>
    <tr>
        <td align="center">
            <img src="./docs/images/Navigation.png" width="400" alt="지능형 항로 네비게이션">
        </td>
        <td align="center">
            <img src="./docs/images/information.png" width="400" alt="실시간 해류 정보 시각화">
        </td>
    </tr>
</table>

### 🤖 AI 기반 지능형 해양 챗봇

- OpenAI API와 실시간 해양 관측 데이터 연동
- 데이터베이스 및 인메모리 캐시 기반 해양 정보 조회
- RAG 기반 사용자 질의응답 및 해양 정보 제공



## 👨‍💻 Roles & Contributions

### 정윤석 | Backend & DevOps

**프로젝트 전체 기여도 : 50%**

| 담당 분야 | 세부 기여 내용 |
| --- | --- |
| Backend | Node.js 및 Express 기반 API 서버 구축 |
| Real-time Processing | WebSocket 기반 AIS 데이터 수신 및 인메모리 캐싱 |
| Data Pipeline | node-cron 기반 공공데이터 수집 및 Bulk Upsert 배치 처리 |
| Spatial Data | Haversine 공식 기반 거리 계산 및 인접 관측소 매칭 |
| Coordinate Conversion | 람베르트 정각 원추 투영법 기반 기상청 격자 좌표 변환 |
| AI | RAG 기반 지능형 해양 챗봇 서버 모듈 설계 |
| Database | PostgreSQL 데이터 관리 및 공간 데이터 연산 |
| DevOps | Microsoft Azure 및 PM2 기반 서버 호스팅 및 배포 환경 구축 |

### 주요 구현 사항

- Haversine 공식을 활용한 반경 5km 내 선박 탐색 및 인접 관측소 매칭 알고리즘 구현
- node-cron을 활용한 공공 해양·기상 데이터 자동 수집 및 DB 적재
- Bulk Upsert를 활용한 공공데이터 동기화
- OpenAI API와 실시간 관측 데이터를 연동한 RAG 기반 챗봇 서버 모듈 설계
- 람베르트 정각 원추 투영법을 적용한 기상청 API 격자 좌표 변환 로직 구현
- Microsoft Azure와 PM2를 활용한 백엔드 서버 배포 및 운영 환경 구축


## 🚨 Troubleshooting

### 1. 공공데이터 API 호출 제한(HTTP 429) 해결

#### 문제 상황

기상청 및 국립해양조사원 OpenAPI 데이터를 node-cron을 활용하여 
주기적으로 수집하고 DB에 적재하는 과정에서 일부 데이터가 누락되는 문제가 발생했습니다.

#### 원인 분석

`Promise.all`을 활용하여 다수의 마리나 관측소 데이터를 동시에 요청하는 과정에서
외부 API 서버의 호출 제한에 도달하여 HTTP 429(Too Many Requests) 오류가 발생하였습니다.

#### 개선 방법

기존의 비동기 병렬 요청 구조를 `for...of`와 `await`를 활용한 비동기 순차 요청 방식으로 변경하고,
Delay 함수를 활용하여 각 API 요청 사이에 1.5초의 대기 시간을 적용했습니다.

#### 데이터 요청 구조 개선

<div align="center">
    <img src="./docs/images/Troubleshooting.png" width="800" alt="공공데이터 API 호출 구조 개선">
    <br>
    <sub>비동기 병렬 요청에서 비동기 순차 요청 및 지연 제어 방식으로 개선</sub>
</div>

#### Before — 비동기 병렬 요청

```javascript
await Promise.all(
    marinaList.map(marina => axios.get(weatherApiUrl))
);
```

#### After — 비동기 순차 요청 및 지연 제어

```javascript
const sleep = (ms) =>
    new Promise(resolve => setTimeout(resolve, ms));

for (const marina of marinaList) {
    const response = await axios.get(weatherApiUrl);

    // 외부 API 호출 제한을 고려한 요청 간격 적용
    await sleep(1500);
}
```

#### 개선 결과

- API 호출 간격 제어를 통한 HTTP 429 오류 해결
- 공공데이터 수집 과정의 데이터 누락 문제 개선
- 주기적 데이터 수집 파이프라인의 안정성 확보

#### Learned

외부 API 연동 과정에서는 처리 속도와 함께 외부 시스템의 호출 제한 및
안정성을 고려해야 한다는 점을 배웠습니다.

또한 네트워크 오류 및 API 호출 제한에 대응하기 위한
Retry 및 Exponential Backoff 전략의 필요성을 학습하였습니다.


### 2. 실시간 AIS 데이터 처리

#### 데이터 특성

AIS 선박 위치 데이터는 지속적으로 갱신되는 실시간 스트리밍 데이터로,
최신 선박 위치를 효율적으로 관리할 필요가 있었습니다.

#### 적용 방법

- WebSocket 기반 실시간 선박 데이터 수신
- JavaScript Map 기반 인메모리 캐시 활용
- 최신 선박 위치 데이터 관리
- 5분 이상 갱신되지 않은 데이터 필터링

#### 설계 목적

실시간 선박 데이터의 특성을 고려한 캐싱 구조를 통해
최신 데이터에 대한 접근을 효율적으로 처리하고,
불필요한 데이터베이스 접근 부담을 줄이고자 하였습니다.

## 📚 What I Learned

- 외부 API 호출 제한을 고려한 안정적인 데이터 수집 구조
- WebSocket 기반 실시간 스트리밍 데이터 처리
- 인메모리 캐싱을 활용한 데이터 관리
- PostgreSQL 기반 데이터베이스 설계 및 공간 데이터 연산
- AI API와 실시간 데이터를 활용한 RAG 서버 설계
- 클라우드 환경에서의 백엔드 서버 배포 및 운영
- Git 및 GitHub를 활용한 팀 프로젝트 관리

## 🚀 Getting Started

<!-- 실제 프로젝트 설치 방법 및 실행 명령어 작성 -->

API 키 및 데이터베이스 접속 정보는 환경변수로 관리하며,
민감한 정보는 저장소에 포함하지 않습니다.

## 🔗 Project Links

<a href="https://app.notion.com/p/3aac4c4acd938011baf5ebf7d4383462?source=copy_link">
    <img src="https://img.shields.io/badge/Notion%20Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white">
</a>
<a href="https://www.youtube.com/watch?v=DuZJzLtazLw">
    <img src="https://img.shields.io/badge/Demo%20Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white">
</a>

---

<div align="center">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=0:082D55,100:258BC4&height=100&section=footer" />
</div>

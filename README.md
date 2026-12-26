<!-- Layout references: anuraghazra/anuraghazra, DenverCoder1/DenverCoder1, zyh3699/awesome-github-readme-profile. Original text and project descriptions. -->

<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="Jeayoung · Backend Developer" />
</p>

<h3 align="center">백엔드 개발자 정재영입니다.</h3>

<p align="center">
  Java와 Spring Boot로 서비스를 개발합니다.<br />
  동시 요청으로 생기는 중복 처리를 막고, 로그와 SQL 실행 계획을 분석해 병목을 개선합니다.
</p>

## 대표 프로젝트

### [KMBBJ](https://github.com/jeayoung98/KMBBJ_BACKEND) · 모의 코인 서비스  🏆 최우수상

자산 규모가 비슷한 사용자를 한 방에 배정하는 매칭 기능을 맡았습니다. 여러 요청이 같은 사용자를 선택하는 문제를 해결하기 위해 Redis Lua로 후보 조회부터 대기열 제거까지 한 번에 처리했습니다.

이후 그룹 단위 조회와 일괄 저장을 적용해 **평균 처리 시간을 12.74초에서 3.48초로** 줄였습니다. 로컬 환경에서 서비스 계층에 5,000명의 요청을 동시에 보냈을 때 중복 매칭과 정원 초과는 각각 0건이었습니다.

[매칭 과정과 단계별 측정 결과](https://github.com/jeayoung98/KMBBJ_BACKEND/blob/main/docs/troubleshooting/matching-queue-optimization.md)

### [ODY](https://github.com/jeayoung98/ody) · 음악 탐색 지도  🏆 SSAFY 특화 프로젝트 2등

약 465만 곡을 소리의 특성에 따라 배치한 지도입니다. 음향 데이터를 16차원 좌표로 변환하는 파이프라인을 구축하고, PostgreSQL의 pgvector와 HNSW 인덱스로 선택한 곡과 가까운 곡을 찾는 기능을 구현했습니다.

[시스템 구조](https://github.com/jeayoung98/ody#4-시스템-아키텍처) · [데이터 처리 과정](https://github.com/jeayoung98/ody#5-데이터-파이프라인)

### [SSOJ](https://github.com/jeayoung98/SSOJ) · 온라인 저지 채점 서버

채점 서버 로그에서 테스트케이스마다 Docker 컨테이너를 생성하고 삭제하는 비용을 확인했습니다. 제출당 컨테이너를 한 번만 띄우고 각 테스트케이스는 새 프로세스에서 실행하도록 변경했습니다. 당시 Python 제출 한 건의 테스트케이스 100개를 채점하는 데 걸린 시간은 **약 44초에서 13초로** 줄었습니다.

[채점 시간 분석](https://github.com/jeayoung98/SSOJ/blob/main/docs/judging-performance-and-reference.md) · [실행 코드](https://github.com/jeayoung98/SSOJ/blob/main/src/main/java/com/example/ssoj/judge/executor/DockerProcessExecutor.java)

## 그 밖의 프로젝트

| 프로젝트 | 주요 작업 |
| --- | --- |
| [AI-CCAS](https://github.com/jeayoung98/AI-CCAS-) · 민원 안내 | 유사 민원과 공식 안내 검색, 근거 충분성 평가, 검색 이력 저장 |
| [아낄지도](https://github.com/jeayoung98/akkiljido) · 위치 기반 가계부 | EC2에 Docker 운영 환경 구축, GitLab CI/CD로 배포 자동화 |
| [돌잡이](https://github.com/jeayoung98/doljabi) · 클라이밍 코치 | 클라이밍 영상에서 다음 동작을 추천하는 모델 실험과 평가 |

## 사용 기술

<p align="center">
  <img src="./assets/skill-icons.svg" width="500" alt="Java, Spring, PostgreSQL, MySQL, Redis, Docker, AWS, Google Cloud" />
</p>

<p align="center">
  <sub>Java · Spring Boot · JPA · PostgreSQL · MySQL · Redis · Docker · AWS · GCP</sub>
</p>

<br />

## 학습 기록

[알고리즘·SQL 풀이](https://github.com/jeayoung98/CodingTest) &nbsp; / &nbsp; [Java](https://github.com/jeayoung98/JavaStudy) &nbsp; / &nbsp; [Spring](https://github.com/jeayoung98/SpringStudy) &nbsp; / &nbsp; [Solved.ac](https://solved.ac/jeayoung98)

# 기획 의도
- 회사 제품 테스트를 위해 여러 종류의 DB가 필요하여 Docker의 격리된 환경을 이용하여 격리된 환경에서 여러 개의 DB를 설치해 사용하기 위함

# 설치 환경
- VM Ware + CentOS7 minimal에 docker 설치

# Docker Hub에서 이미지 가져오기
- 설치 할 DB : Oracle, Tibero, PostgreSQL

> https://hub.docker.com/

> 해당 링크에서 DB를 검색하여 이미지를 가져올 수 있음
 
![image](https://user-images.githubusercontent.com/80493595/205492539-e25704da-e906-48f0-bbcb-caeb8084070f.png)

# 각 DB 설치 수행
- 이미지를 다운 받아 설치 과정을 통해 DB 설치
  * Tibero의 설치 과정을 하나의 예시로 파일로 첨부
[Docker_Tibero.docx](https://github.com/kimkim0999/Doker/files/10148587/Docker_Tibero.docx)

> Tibero 이미지 : docker pull dimensigon/tibero

> Oracle 이미지 : docker pull truevoly/oracle-12c

> PostgreSQL 이미지 : docker pull postgres

# DB 연결 테스트
- DBeaver를 통해 DB 연결 테스트 수행
- Tibero의 경우 DBeaver에는 따로 없어서 추가 필요


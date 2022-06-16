## Diagram

![git-flow](https://user-images.githubusercontent.com/62940574/174055786-b6e21049-7aa1-44db-93dd-a72a8af8cf6b.png)

## Description

### Naming Rules

Branch 유형 | Desc | Example
-- | -- | --
main | 기본 브랜치 |
develop | 개발 브랜치 |  
release/ | 릴리즈(정기) | v1.4.0_20220527 
hotfix/ | main 발생 이슈 즉시 수정 | hotfix/23/userMismatch
feature/ | 기능 개발 및 추가 사항 | feature/12/feed, feature/feed

### Branch 작업 순서

1. develop 브랜치로 부터 feature 브랜치 생성
2. develop 브랜치로 부터 release 브랜치 생성
3. feature/release 브랜치 push
4. release <- feature PR
5. main <- release PR
6. 태그 생성
7. develop <- release PR
8. feature 브랜치 삭제

### Tag

- main에 머지되면 main 기준으로 생성
- 명명 규칙은 release/hotfix 브랜치 명과 동일하게 작성
  - v1.4.0_20220627
  - v1.4.1_20220628
  - v1.4.2_20220629

### 릴리스 생성 규칙

정기 릴리스는 minor 버전 업
비정기/핫픽스는 patch 버전 업
major 버전은 대규모 개발에 한해서 사용

v.1.14.0_20210927 → Outstagram 7월 정기 배포
v.1.14.1_20210728 → Outstagram Hotfix
v.1.14.2_20210729 → Outstagram 비정기 릴리스

`v.{major}.{minor}.{patch}_{yyyymmdd}`

## References

- https://jeffkreeftmeijer.com/git-flow/
- https://medium.com/daangn/deploy-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5-%ED%99%9C%EC%9A%A9-%EB%B0%A9%EB%B2%95-545f278ca878
- https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html
- https://www.perforce.com/blog/vcs/best-branching-strategies-high-velocity-development#:~:text=Branching%20strategies%20%E2%80%94%20like%20feature%20branching,the%20feedback%20they%20need%20quickly.
- https://blog.ull.im/engineering/2019/06/25/git-workflow-for-ci-cd.html
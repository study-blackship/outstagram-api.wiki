## Issue Convention

`{요구사항 제목 or 구현할 기능의 제목}`

### Examples
- Issue : `유저 로그인 가능 구현`

## Branch Convention

`{branch header}/{issue number}/{short description}`

- branch header rule
  - main : 배포 가능한 상태의 브랜치
  - develop : 개발을 진행하는 브랜치
  - feature : 새로운 기능 개발 및 버그 수정이 필요할 때마다 `develop` 브랜치로부터 분기 
  - hotfix : `main`(배포 가능한 상태)에서 긴급하게 수정을 해야할 경우 `main`로부터 분기, 초기에는 사용 x
  - release : 이번 출시 버전을 준비하는 브랜치, 초기에는 사용 x

- example : `feature/2/login`, `feature/signup`

## Commit Convention

`{commit header}: {commit title} (#{issue number})`

- commit header rule
    - feat : 새로운 기능에 대한 커밋
    - fix : 버그 수정에 대한 커밋
    - build : 빌드 관련 파일 수정에 대한 커밋
    - chore : 그 외 자잘한 수정에 대한 커밋
    - ci: CI 관련 설정 수정에 대한 커밋
    - perf: 코드 성능 개선에 대한 커밋
    - docs : 도큐먼트에 수정에 대한 커밋
    - style : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
    - refactor : 코드 리팩토링에 대한 커밋
    - test : 테스트 코드 수정에 대한 커밋

- example : `feat: Add Card create logic (#12)`
- commit message rule
  - 헤더를 반드시 붙이도록 하며, 메시지는 한글 또는 영어로 작성한다.   
  - 본문은 최대한 상세하게 한글 또는 영어로 작성하도록 한다.

## References
- https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html
- https://codingsight.com/git-branching-naming-convention-best-practices/
- https://deepsource.io/blog/git-branch-naming-conventions/
- https://hackernoon.com/git-branch-naming-convention-7-best-practices-to-follow-1c2l33g2
- https://codingsight.medium.com/git-branching-naming-convention-best-practices-a71d5603373a
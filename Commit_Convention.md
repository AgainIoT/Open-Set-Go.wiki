## Commit Message Convention

Open-Set-Go 프로젝트에서는 **commit message convention**을 사용하고 있습니다.

### Git Comment Template 적용

Git Comment Template을 적용하기 위해서는 다음과 같은 command를 작성해야 합니다.

```bash
git config --local commit.template .gitmessage.txt
```

### Commit Convention

```bash
git commit

<타입> : <제목> #<이슈 넘버>

<본문>

#--------- example ---------#
git commit

Feat : Octokit.js를 활용하여 파일 commit 기능 모듈화하여 추가 #4

Octokit.js를 활용하여 LICENSE, .gitignore, .gitmessage.txt 자동으로 올릴 수 있도록 함.
#--------- example ---------#
```

### Commit Type

| 타입     | 내용                                                                 |
| -------- | -------------------------------------------------------------------- |
| Init     | 개발 환경 초기 세팅                                                  |
| Fix      | 버그 수정                                                            |
| Update   | Fix와 달리 원래 정상적으로 동작했지만 보완의 개념                    |
| Rename   | 파일 혹은 폴더명을 수정하는 경우                                     |
| Docs     | 문서를 수정한 경우                                                   |
| Comment  | 필요한 주석 추가 및 변경                                             |
| Refactor | 코드 리팩토링 (결과의 변경 없이 코드의 구조를 재조정, 가독성을 높임) |
| Test     | 테스트 코드                                                          |
| Chore    | 그 외 자잘한 수정                                                    |


## DCO

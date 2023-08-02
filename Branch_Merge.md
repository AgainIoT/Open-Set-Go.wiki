## GitLab-flow
브랜치 전략은 기본적으로 <a href="https://about.gitlab.com/blog/2023/07/27/gitlab-flow-duo/">GitLab-flow</a>를 따릅니다.

|Branch|Details|
|---|---|
| production | 해당 브랜치에 푸쉬하면 CD를 통해 배포되며, 실제로 Client가 사용하게 되는 브랜치입니다. staging 브랜치에서 안정화된 코드만 올라오게 됩니다. |
| staging | 해당 브랜치에 푸쉬하면 CD를 통해 테스트 환경에 배포되며, 개발자 및 기여자들이 테스트/안정화 할 수 있는 브랜치입니다. main 및 feature(hotfix) 브랜치에서 올라오게 됩니다. |
| main | feature 브랜치에서 pull request -> code review의 과정을 거쳐서 올라오게 됩니다. |
| feature | milestone 및 issue가 생성되면, maintainer(팀 또이오티)에 의해 feature/#issue 브랜치가 만들어지게 되고, 해당 브랜치에서 새로운 기능 개발 및 기능 수정이 이뤄지게 됩니다. |

## Issue & Branching
### Project Developer(팀 또이오티)
Projectr Developer, 즉 또이오티 멤버의 경우 저장소에 대해 write 권한이 존재하기 때문에 개발(커밋) 시 아래와 같은 절차로 진행하시면 됩니다.(팀 멤버로 활동할 분들은 yunminwo121@kookmin.ac.kr로 문의 주세요! 적극 환영합니다.)

**Branch Naming & Pull Request**
1. 이슈를 등록하고 담당자(해당 부분을 개발할 사람)를 할당합니다. (예: 이슈 번호 5)
2. main으로부터 `feature/5` 브랜치를 생성합니다.
3. 커밋 로그에는 반드시 이슈 번호를 명시합니다. (예: `Feat : Open-Set-Go 기능 추가 #5`)
4. `feature/5` 브랜치에 작업을 마치고 브랜치를 origin에 push합니다.
5. `main` <- `feature/5`간의 pull request를 만들어 assignee( client: @ancy0 / server: @ymw0407 ), reviwer(오픈소스 관리자 및 해당 부분 담당자 1명 이상)
6. pull request asignee는 `feature/5` 브랜치를 모든 reviewer의 리뷰 후 문제가 없으면 main 브랜치에 머지합니다.
7. pull request asignee는 `feature/5` 브랜치를 삭제하고 5번 이슈를 닫습니다.
8. `main` branch에서 전체적인 테스트가 진행되어 기능에 대한 보장이 되었다면 `staging` 브랜치로 머지하여 안정성 테스트를 테스트 환경에서 진행합니다.
9. 모든 테스트를 진행한 이후 `production` 브랜치로 머지하여 tag를 만들어 버전을 관리하고, client에 배포합니다.

### Contributer
멤버가 아닌 분들이 코드에 기여하고자 하는 경우 일반적으로 fork를 통해 수정 및 커밋을 하고 pull request를 요청하게 됩니다. 이렇게 할 경우 프로젝트 멤버가 이슈를 등록하고 `feature` 브랜치를 활용하는 것과는 다른 프로세스로 진행하게 될텐데요. 다음과 같은 절차로 pull request를 해주시면 감사하겠습니다.

- 가능하면 코드 수정 전에 이슈를 등록하여 또이오티 팀 멤버들과 함께 논의를 먼저 한 뒤 진행하는 것이 좋을 것 같습니다. (권고 사항, 예: 이슈 번호 7)
- 위에 설명한 **Branch Naming & Pull Request** 절차에서 `feature` 브랜치를 생성하는 대신, fork한 저장소의 `main` 브랜치에 작업을 진행합니다.
- 커밋 로그 작성 시 이슈 번호가 있다면 명시합니다. (권고 사항, 예: "또이오티 팀과 논의했던 이런 기능. #7")
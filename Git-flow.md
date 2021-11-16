## main - develop - feature
- 3개의 브랜치를 사용한다.
- 처음에 main을 기준으로 develop을 생성한다.
- 각 기능마다 develop을 기준으로 feature를 생성해서 개발을 진행한다.
- 개발하던 중 develop에 새로운 commit이 추가되면, feature의 base 해시값이 변경된 것이므로 develop의 가장 최신 commit으로 rebase한다.
- 개발을 완료하면 feature -> develop으로 PR을 생성한다.
- 코드 확인 후 develop에 squash-merge한다. 이는 여러 개의 commit을 하나의 commit으로 압축하여 커밋 그래프를 단순하게 가져가기 위한 전략이다.
- 배포를 할 때는 develop -> main으로 PR을 생성한다.
- 코드 확인 후 main에 squash-merge한다. 그리고 develop에 해당 commit을 반영하기 위해 pull(fetch + merge)한다.
- 배포를 버전별로 관리하기 위해 main에 tag를 붙인다.

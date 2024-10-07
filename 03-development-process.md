# 개발 프로세스

이 애플리케이션은 수정된 Feature 모델을 사용하여 개발됩니다.
**main** 브랜치에는 직접 커밋 및 머지할 수 없습니다.
모든 기능은 별도의 feature 브랜치에서 개발되며, Pull request/peer의 merge를 통해 main 브랜치로 병합됩니다.

## 브랜치 네이밍 규칙

모든 브랜치는 다음과 같은 규칙에 따라 이름을 지정해야 합니다:

- `feature/{issue type}-issue-{number}`: 새로운 기능 추가 시 사용
- `bugfix/{issue type}-issue-{number}`: 버그 수정 시 사용

예시:
- `feature/engine-issue-15469`
- `bugfix/ui-issue-15469`

> `{issue type}`은 개발 중인 기능이나 버그의 주요 영역 (예: `engine`, `ui`, `network`)을 의미합니다.

## 커밋 규칙

커밋 전에는 **pre-commit** 훅을 적용하여 코딩 스타일을 통일한 후에만 커밋할 수 있도록 설정됩니다. 개발자들은 아래 순서를 따릅니다:

1. `main` 브랜치 최신화: `git pull origin main`
2. Feature 브랜치 생성: `git checkout -b feature/engine-issue-15469`
3. 요구 사항에 맞춰 개발 수행
4. 커밋 전 `pre-commit` 훅을 통해 코드 스타일 통일
5. 코드 커밋 및 원격 저장소로 푸시
6. 코드가 **[PR 체크리스트](#pr-checklist)** 기준을 충족할 경우, Pull Request 생성
7. 지정된 pair로부터 코드 리뷰 요청 및 Slack에 노션 남기기
8. 리뷰어가 제공한 리뷰 내용 반영
9. 리뷰 완료 후 PR merge

## 개발 시 주의할 점

- feature 브랜치에 개발을 할 때에는 꼭 브랜치 전략에 따라 작업하기
- 개발할 때는 git commit을 자주 남기기 (큰 기능 하나에 대해 세부 체크포인트마다 커밋)
- 코드 리뷰가 편하게 주석을 자주 달자 (함수별, 함수 내 핵심 로직별)

## PR Checklist

Pull Request를 생성할 때는 다음 사항들을 반드시 확인해야 합니다:
- 요구 사항에 맞춰 코드가 완성되었으며, 수용 기준(acceptance criteria)을 충족했는가?
- 해당 기능/버그에 대한 자체적인 테스트가 완료되었는가?
- 빌드가 성공적으로 통과되었는가?
- (**) pre-commit을 돌렸는가?

PR 형식:
```markdown
# PR 제목
[feature/engine-issue-15469] 엔진 기능 추가

### PR 타입(하나 이상의 PR 타입을 선택해주세요)
-[] Feat : 새로운 기능 추가
-[] Bug : 버그 발견
-[] Fix : 버그 수정
-[] Docs : 문서 수정
-[] Style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
-[] Refactor : 코드 리펙토링

## 변경 사항
- 엔진 모듈 개발 완료
  - 속도 계산 로직 추가
  - 중력 및 충돌 처리 기능 구현
- 관련 테스트 케이스 작성 (5개 테스트 통과)

## 테스트 결과
- 유닛 테스트: 성공 (5/5)
- 통합 테스트: 성공

## 참고 사항
- 아직 UI 연동은 되어 있지 않음 (다음 이슈에서 처리 예정)
- 추가적인 코드 리뷰 요청 (리뷰어: Team Member 1)

## 리뷰 요청
- [ ] 코드 로직 검토
- [ ] 성능 최적화 가능성 평가
```

PR은 지정된 pair와 리뷰 후 Slack 채널에 알림을 전송하고, PR 검토 후 merge 방식으로 병합합니다. 

## Slack 알림 예시
- "[PR] feature/engine-issue-15469 기능 개발 완료 - 리뷰 요청합니다."
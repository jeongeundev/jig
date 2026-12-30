# 작업 목록

이 명세는 아직 티켓 기능이 없는 jig 로 구현하므로 `plan.md` 를 쓴다. 훅 동작은 바뀌지 않아 새 단위 테스트는 없고, 스킬은 시험 저장소에서 실제로 실행해 확인한다.

## spec-skill
- 파일: `skills/spec/SKILL.md`
- 내용: spec.md 「동작」 1~5. 첫 목표 문장도 "함께 정할 것을 매니저가 혼자 정하지 않는다"로 바꾼다.
- 먼저 확인: 지금 스킬로 수용 기준 1을 실행해 기술 선택을 묻는 것을 기록한다 (바꾸기 전 상태).
- 검증: 수용 기준 1~6, 8, 9
- 주의: 특정 도구 이름에만 의존하지 마라. 이유: Codex 도 같은 파일을 읽는다. 길게 늘리지 마라. 이유: `AGENTS.md` 의 "스킬은 짧게".

## build-tickets
- 파일: `skills/build/SKILL.md`
- 내용: spec.md 「동작」 6
- 검증: 수용 기준 7. `plan.md` 가 있는 명세도 끝까지 진행되는지 한 번 확인한다.
- 주의: 역할 분리나 티켓별 PR 을 넣지 마라. 이유: 다음 단계의 범위다.
- depends: spec-skill

## bootstrap-questions
- 파일: `skills/bootstrap/SKILL.md`
- 내용: 2단계 질문을 한 번에 하나로. 스택은 추천안·대안·포기하는 것을 말하고 함께 정한 뒤 이해 확인, 그 문장은 `docs/adr/0001-stack.md` 에 남긴다.
- 검증: 빈 폴더에서 스택을 정하는 데까지 실행해 확인한다.
- depends: spec-skill

## docs-and-version
- 파일: `templates/AGENTS.md`(문서 표의 「명세·계획」), `templates/docs/specs/README.md`, `README.md`, 두 `plugin.json`
- 내용: `plan.md` 설명을 GitHub Issues 로 바꾸고 `gh` 를 필요한 것에 추가. 버전 0.2.0.
- 검증: 수용 기준의 자동 확인 네 가지
- depends: build-tickets, bootstrap-questions

# annual-business-plan-dashboard

배합사료회사(양계·양돈)의 연간 경영계획 발표자료를 대시보드 HTML로 만드는 Claude 스킬(플러그인)입니다.

- 필수 입력: 계획연도, 축종·제품별 판매량 목표, 매출·영업이익 목표
- 내부 수치는 사용자가 준 값만 사용하고, 없으면 "미입력"으로 표시
- 외부 환경(곡물 시세·환율 등)은 출처·기준일과 함께 표기
- 기본 10개 섹션, 발표 모드·인쇄 지원, 외부 라이브러리 없이 동작

## 구성
```
.claude-plugin/plugin.json
skills/annual-business-plan-dashboard/SKILL.md
```

# ## 📦 UI 패키지 관리 방식 결정 (모노레포 vs 서브모듈)

- 팀 내 공용 UI 컴포넌트는 `/packages/ui`로 모노레포 방식 관리
- pnpm workspace + TurboRepo 기반
- Submodule은 독립 배포에는 적합하지만 협업 효율, 유지보수 이슈 있음

✅ 최종 결정: **모노레포 방식**
✅ 사용 도구: pnpm, TurboRepo, Storybook

🔗 자세한 결정 근거 및 비교 분석:
👉 [Notion 문서 보기](https://www.notion.so/UI-Monorepo-vs-Git-Submodule-213ecdd53fa480f5ae1cd31a6533b5c3?source=copy_link)

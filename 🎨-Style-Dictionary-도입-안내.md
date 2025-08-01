✅ Style Dictionary란?
디자인 시스템의 색상, 폰트, 여백 등 디자인 토큰을 코드로 관리할 수 있는 오픈소스 도구입니다.
Figma에서 정의한 스타일을 JSON 형태로 추출하여 SCSS, CSS 변수, JS 객체 등 다양한 형태로 변환해주는 역할을 합니다.

✅ 왜 도입했나요?
디자이너 → 개발자 간 스타일 공유가 어려웠음 (Figma ↔ 코드 수동 복사)

테마/다크모드 지원 필요성이 증가

중복 변수/하드코딩으로 인한 유지보수 비용 증가

시스템 확장을 고려해, 토큰 기반 디자인 시스템 구조로 이동

🛠 팀원이 해야 할 것
새로운 디자인 토큰 추가 시:
/packages/styles/tokens/의 JSON 파일에 추가
→ 이후 pnpm build 실행으로 자동 반영

스타일 토큰 사용 시:
기존 SCSS, Tailwind 변수 등에서 아래처럼 사용 가능

scss
Copy
Edit
// SCSS 사용 예시
color: var(--color-primary);

// CSS 변수로 추출된 예시 (자동 생성됨)
:root {
  --color-primary: #000000;
  --spacing-md: 16px;
}
📦 현재 구조
pgsql
Copy
Edit
packages/
├── styles/
│   ├── tokens/          ← JSON 디자인 토큰 정의
│   │   └── color.json
│   │   └── spacing.json
│   ├── build/           ← Style Dictionary가 토큰 빌드 후 결과물 생성
│   │   └── scss/
│   │   └── css/
│   ├── style-dictionary.config.js
│   └── package.json
💡 템플릿 예시
tokens/color.json
json
Copy
Edit
{
  "color": {
    "primary": { "value": "#000000" },
    "secondary": { "value": "#666666" }
  }
}
style-dictionary.config.js
js
Copy
Edit
const StyleDictionary = require('style-dictionary');

module.exports = {
  source: ['tokens/**/*.json'],
  platforms: {
    scss: {
      transformGroup: 'scss',
      buildPath: 'build/scss/',
      files: [{
        destination: '_variables.scss',
        format: 'scss/variables'
      }]
    },
    css: {
      transformGroup: 'css',
      buildPath: 'build/css/',
      files: [{
        destination: 'variables.css',
        format: 'css/variables'
      }]
    }
  }
};
📤 Figma → JSON 내보내는 방법 (선택사항)
Figma Tokens Plugin 또는 [Token Studio](https://tokens.studio/) 플러그인 사용
→ Style Dictionary에 맞는 .json 포맷으로 추출

🚀 루트 빌드 자동화
루트 package.json에 이미 다음과 같이 스크립트가 등록되어 있습니다:

json
Copy
Edit
{
  "scripts": {
    "build": "turbo run build"
  }
}
따라서 다음 명령어로 Style Dictionary 포함 전체 패키지 빌드 가능합니다:

bash
Copy
Edit
pnpm build
→ 내부적으로 packages/styles의 build 스크립트 실행됨
("build": "style-dictionary build")

🧪 개발 중 참고 사항
빌드 결과물은 버전관리(Git)에 포함되지 않도록 .gitignore에 /build 디렉토리 추가 권장

새로운 플랫폼(Swift, Android XML 등)으로도 확장 가능

스타일 토큰 이름은 kebab-case로 통일 권장 (ex. color-primary)
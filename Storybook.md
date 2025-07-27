
# 📚 Storybook이란?

## 정의
- UI 컴포넌트를 **독립적으로** 개발하고 테스트할 수 있는 도구
- 컴포넌트의 다양한 상태(stories)를 시각적으로 확인
- 살아있는 문서 역할도 함

## 왜 사용하나?
✅ **독립 개발**: 전체 앱 없이도 컴포넌트 개발 가능

✅ **시각적 테스트**: 다양한 props 조합을 한눈에 확인

✅ **문서화**: 컴포넌트 사용법을 자동으로 문서화

✅ **협업**: 디자이너, 기획자와 컴포넌트 상태 공유

✅ **품질**: 엣지 케이스 미리 발견

## 실무에서의 가치
- 컴포넌트 라이브러리 구축 필수 도구
- 디자인 시스템 관리
- QA 테스트 도구
- 클라이언트 리뷰용

# 🚀 Storybook 실행
cd packages/ui
pnpm storybook

브라우저에서 http://localhost:6006 자동으로 열림

🎮 주요 기능:
- 사이드바: 컴포넌트/스토리 탐색
- 캔버스: 컴포넌트 실제 렌더링
- Controls: props 실시간 조정
- Actions: 이벤트 로그 확인
- Docs: 자동 생성된 문서

📁 Button.stories.tsx 파일 구조 해부

```import type { Meta, StoryObj } from '@storybook/react'
import Button from './Button'

// 🏷️ 1. Meta: 컴포넌트 전체 설정
const meta: Meta<typeof Button> = {
  title: 'Base/Button',           // 사이드바에서 보일 경로
  component: Button,              // 대상 컴포넌트
  parameters: {                   // Storybook 설정
    docs: {
      description: {
        component: '버튼 컴포넌트 설명'
      }
    }
  },
  argTypes: {                     // Controls 패널 설정
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary']
    },
    size: {
      control: { type: 'select' },
      options: ['sm', 'md', 'lg']
    },
    onClick: {
      action: 'clicked'           // Actions 패널에서 로깅
    }
  }
}

export default meta
type Story = StoryObj<typeof meta>

// 🎭 2. Stories: 컴포넌트의 다양한 상태들
export const Default: Story = {
  args: {                         // 기본 props
    children: '기본 버튼'
  }
}

export const Primary: Story = {
  args: {
    variant: 'primary',
    children: 'Primary 버튼'
  }
}

// 🎨 3. 복잡한 Story: 여러 컴포넌트 조합
export const AllSizes: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: '1rem' }}>
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  )
}
```
# 🎭 다양한 Story 작성 패턴
```
// 패턴 1: 기본 Story (args 사용)
export const Basic: Story = {
  args: {
    children: '기본 버튼',
    variant: 'primary'
  }
}
```
```
// 패턴 2: 커스텀 렌더링 (render 사용)
export const CustomRender: Story = {
  render: (args) => (
    <div className="p-4 bg-gray-100">
      <Button {...args}>커스텀 스타일</Button>
    </div>
  ),
  args: {
    variant: 'secondary'
  }
}
```
```
// 패턴 3: 상태별 조합 보기
export const AllStates: Story = {
  render: () => (
    <div className="space-y-4">
      <div>
        <h3>Normal</h3>
        <Button>Normal Button</Button>
      </div>
      <div>
        <h3>Disabled</h3>
        <Button disabled>Disabled Button</Button>
      </div>
      <div>
        <h3>Loading</h3>
        <Button>Loading...</Button>
      </div>
    </div>
  )
}
```
```
// 패턴 4: 인터랙션 포함
export const WithActions: Story = {
  args: {
    children: '클릭하세요',
    onClick: () => alert('버튼 클릭됨!')
  }
}

// 패턴 5: 다크 모드 테스트
export const DarkMode: Story = {
  args: {
    children: '다크 모드 버튼'
  },
  parameters: {
    backgrounds: { default: 'dark' }
  }
}
```


# 📋 새 컴포넌트용 Story 템플릿

// 파일명: ComponentName.stories.tsx
```
import type { Meta, StoryObj } from '@storybook/react'
import ComponentName from './ComponentName'

const meta: Meta<typeof ComponentName> = {
  title: 'Base/ComponentName',  // 카테고리 수정
  component: ComponentName,
  parameters: {
    docs: {
      description: {
        component: '컴포넌트 설명을 여기에 작성하세요.'
      }
    }
  },
  argTypes: {
    // 주요 props들 설정
    // children: {
    //   control: { type: 'text' },
    //   description: '내용'
    // },
    // variant: {
    //   control: { type: 'select' },
    //   options: ['option1', 'option2'],
    //   description: 'variant 설명'
    // },
    // onClick: {
    //   action: 'clicked'
    // }
  }
}

export default meta
type Story = StoryObj<typeof meta>

// 기본 Story
export const Default: Story = {
  args: {
    // 기본 props 값들
  }
}

// 주요 variants
export const Variant1: Story = {
  args: {
    // variant1용 props
  }
}

export const Variant2: Story = {
  args: {
    // variant2용 props
  }
}

// 엣지 케이스들
export const WithLongContent: Story = {
  args: {
    // 긴 내용 테스트
  }
}

export const Disabled: Story = {
  args: {
    disabled: true
  }
}

// 전체 조합 보기
export const AllVariants: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: '1rem', flexWrap: 'wrap' }}>
      <ComponentName>Default</ComponentName>
      <ComponentName variant="variant1">Variant 1</ComponentName>
      <ComponentName variant="variant2">Variant 2</ComponentName>
      <ComponentName disabled>Disabled</ComponentName>
    </div>
  )
}
```
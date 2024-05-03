# 🌿 Git Branch 전략

## 🎯 전체 구조
- **`main`**
    - **대외적인 공개를 목표**로 합니다
    - 언제든지 즉시 **배포(Production)** 가 가능한 상태여야 합니다.
- **`dev`**
    - 다음 버전 출시를 준비합니다.
    - 실행 가능한 코드 단위이어야 합니다.
    - `dev` 브랜치로 들어오는 **모든 코드는 리뷰를** 거치게 됩니다.
- **`feat`**
    - 기능 단위로 개발을 진행하는 브랜치입니다.
    - **브랜치 네이밍**은 아래 양식을 지켜주세요 🙏
        - `feat/{기능 이름}`
        - ex) `feat/modeling`, `feat/eda`, `feat/preprocess`

## 🚀 작업 흐름
- **아래 순서와 같이** 작업이 진행됩니다.
    - **`feat` → PR(코드 리뷰) → `dev` → Testing → `main` → Production**
        - **`feat` → PR(코드 리뷰)  → `dev`**
            1. `feat` 에서 각 기능 개발을 수행합니다.
            2. 완성된 기능은 `dev` 로 PR 합니다.
            3. PR에 배정된 **코드 리뷰**가 완료되면, `dev`로 merge를 승인합니다.
        - **`dev` → Testing → `main` → Production**
            1. 배포할 준비가 완료되면 `dev` 에서 `main` 으로 PR 합니다.
            2. **Testing**을 수행하고 이상이 없으면, `main`로 merge를 승인합니다.
            3. `버전 태그`가 커밋에 존재하는 경우, `main` 을 바탕으로 **Production**를 진행합니다.

## 🔒 Branch Protection 규칙
- `main` 및 `dev` 브랜치에 다음과 같은 규칙을 적용했습니다:
    - **Pull Request 필요**: Merge 전에 최소 1명의 Approve가 필요합니다.
    - **설정 우회 불가**: 관리자 권한이 있어도 규칙을 지켜야 합니다.
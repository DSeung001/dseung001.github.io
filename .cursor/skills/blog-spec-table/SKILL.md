---
name: blog-spec-table
description: >-
  기술 블로그 본문에 서버 사양 같은 짧은 키-값 표를 spec-table 쇼트코드로 넣는다.
  사용자가 사양 표, 스펙 표, 서버 사양, 키-값 표, spec-table을 요청할 때 적용한다.
---

# 사양 표

프런트매터, H1 금지, Hugo 빌드는 저장소 루트 `AGENTS.md`를 따른다. 문장 말투는 바꾸지 않는다. 표 칸의 글자만 넣고, HTML 표는 본문에 직접 쓰지 않는다.

## 넣는 법

본문에 `spec-table` 쇼트코드를 쓴다. 한 줄이 한 행이고, 첫 `|` 왼쪽이 항목, 오른쪽이 값이다. 값에는 인라인 마크다운을 쓸 수 있다. 쇼트코드 위아래는 빈 줄로 둔다.

```markdown
{{< spec-table >}}
운영체제 | Ubuntu 24.04
플랜 (Bundle ID) | `micro_3_0`
vCPU | 2 코어
메모리 (RAM) | 1 GB
{{< /spec-table >}}
```

- 항목과 값이 없는 빈 줄은 무시된다.
- `|`가 없는 줄은 빌드 오류다.
- 값 안의 `|`는 값으로 유지된다.
- 렌더링과 글꼴, 구분선은 `layouts/shortcodes/spec-table.html`과 `assets/css/extended/custom.css`의 `.spec-table`이 담당한다. 글마다 여백이나 글자 크기를 따로 넣지 않는다.

## 스타일

- 항목과 값의 글꼴 크기, 굵기, 글꼴 종류는 본문과 같다. 항목만 보조 색이다.
- 행 구분선은 표의 왼쪽 끝에서 오른쪽 끝까지 이어진다.

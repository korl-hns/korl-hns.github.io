# korl-hns.github.io

대한이비인후과학회 소프트웨어 목록 페이지입니다.

**👉 사이트 바로가기: [korl-hns.github.io](https://korl-hns.github.io/)**

## 공통 디자인 (`design/v1/korl.css`)

학회 이름으로 배포하는 모든 웹 도구가 같은 색·글꼴·버튼·카드 모양을 쓰도록 하는 기준 파일입니다.

- 공개 주소: https://korl-hns.github.io/design/v1/korl.css
- 각 앱은 이 파일을 자기 저장소에 **그대로 복사**해 두고, 앱 전용 CSS를 그 뒤에 얹습니다. 링크로 불러오지 않는 이유는 기준 파일이 바뀌어도 앱이 갑자기 깨지지 않게 하고, 앱이 외부 요청 없이(CSP `'self'`) 오프라인에서도 동작하게 하기 위해서입니다.
- 앱 맨 위에는 학회 머리띠(`.korl-bar`)를 둡니다. 예시는 이 저장소의 `index.html`에 있습니다.
- 작은 수정은 `v1` 안에서 고치고, 각 앱이 원할 때 사본을 바꿉니다. 색 체계 변경처럼 앱이 깨질 수 있는 변경은 `design/v2/`로 냅니다.
- 학회 공식 로고나 색이 정해지면 `:root` 변수 값만 바꿉니다.

| 구분 | 이름 |
| --- | --- |
| 변수 | `--bg` `--card` `--text` `--muted` `--line` `--accent` `--accent-ink` `--error-*` `--warn-*` `--info-*` `--ok` `--font` `--mono` `--radius` `--width` `--gutter` |
| 배치 | `.korl-bar` `.top` `main` `.foot` |
| 구성 요소 | `.card` `.btn` (`.primary` `.secondary` `.ghost`) `.tag` `.notice` `.row` `.sub` `.small` `.hidden` |

## 도구 추가

`index.html`의 `.apps` 안에 `article.card.app` 하나를 복사해 이름, 설명, 대상, 주소를 바꿉니다.

# 글꼴서랍 원격 카탈로그

DaVinci Resolve용 글꼴서랍이 자동으로 확인하는 공개 폰트 카탈로그입니다.

## 공개 주소

`https://hosuproduction-netizen.github.io/catalogJson/catalog.json`

## 폰트 목록 갱신

1. 글꼴서랍 패키지의 `catalog-manager/index.html`을 엽니다.
2. 폰트를 등록하고 **GitHub용 catalog.json 저장**을 누릅니다.
3. 내려받은 `catalog.json`으로 저장소 루트의 기존 파일을 교체합니다.
4. 변경 사항을 커밋합니다.
5. GitHub Pages 게시 후 설치된 글꼴서랍이 실행 시 또는 최대 6시간 안에 새 목록을 확인합니다.

## GitHub Pages 최초 설정

저장소의 **Settings → Pages → Build and deployment**에서 다음을 선택합니다.

- Source: **Deploy from a branch**
- Branch: **main**
- Folder: **/(root)**

## 안전 규칙

- `schemaVersion`은 현재 `1`입니다.
- 원격 JavaScript는 사용하지 않고 JSON만 게시합니다.
- 폰트 파일·공식 출처·다운로드·라이선스 주소는 HTTPS만 사용합니다.
- 글꼴서랍은 형식 검증에 실패한 카탈로그를 적용하지 않습니다.

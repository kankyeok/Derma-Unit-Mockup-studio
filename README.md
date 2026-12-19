# 더마뷰티unit 박스 목업 스튜디오

박스 전개도(AI · PDF · PNG · JPG)를 올리면 접힌 3D 박스로 바꿔 주는 웹 도구예요. 배경 없는 PNG와 360° 회전 GIF로 저장할 수 있어요.

- 설치 없이 브라우저에서 바로 써요 (Chrome · Edge · Safari 최신 버전).
- 올린 파일은 **내 컴퓨터 브라우저 안에서만** 처리돼요. 어떤 서버로도 업로드되지 않아요.
- 서버 코드가 없는 정적 사이트라 GitHub Pages에 그대로 올리면 돼요.

## GitHub에 올리기

1. GitHub에서 새 저장소(repository)를 만들어요. 회사 파일 보안이 걱정되면 **Private**으로 만드세요.
2. 이 폴더 안의 파일을 **전부** 저장소 맨 위(루트)에 올려요.
   - 웹에서: 저장소 화면 → **Add file → Upload files** → 폴더 안 파일과 `standard_fonts`, `wasm` 폴더를 통째로 끌어다 놓기 → **Commit changes**
   - 터미널에서:
     ```bash
     git init
     git add .
     git commit -m "박스 목업 스튜디오"
     git branch -M main
     git remote add origin https://github.com/kankyeok/Derma-Unit-Mockup-studio.git
     git push -u origin main
     ```
3. 저장소 **Settings → Pages** → Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 고르고 Save.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 주소로 열려요.

> GitHub Pages는 무료 계정에서는 **Public 저장소**만 지원해요. Private 저장소로 Pages를 쓰려면 유료 플랜(Pro · Team 등)이 필요해요. 사이트 주소를 아는 사람은 누구나 열 수 있지만, 올린 전개도 파일은 그 사람 브라우저 안에서만 처리돼요.

## 내 컴퓨터에서 열기

`index.html`을 더블클릭하면 브라우저 보안 규칙 때문에 PDF·AI 읽기와 예시 박스가 안 될 수 있어요. 폴더에서 간단한 로컬 서버를 띄워 여세요.

```bash
cd Derma-Unit-Mockup-studio
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 사이트 전체 (화면 · 3D 렌더러 · 전개도 해석 · 사용법) |
| `pdf.min.mjs`, `pdf.worker.min.mjs` | PDF · AI 파일 읽기 (pdf.js). 없으면 인터넷의 CDN에서 대신 불러와요 |
| `cmaps.json` | PDF 안 한글 글꼴 표시용 문자표 |
| `standard_fonts/`, `wasm/` | pdf.js가 쓰는 기본 글꼴과 이미지 해독기 |
| `sample.jpg` | 처음 열 때 보이는 예시 전개도 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 내보내게 하는 표시 |

## Claude 버전과 다른 점

- **"이 배치 기억하기"** 로 저장한 배치는 이 사이트에서는 **각자 브라우저에만** 저장돼요. 팀원끼리 자동으로 공유되지 않아요. Claude 안에서 열 때만 팀 공유가 돼요.
- PNG · GIF는 일반 파일 다운로드로 저장돼요.

## 레퍼런스 이미지 보고 모양 고르기

카드형이나 구조가 복잡한 박스가 이상하게 접히면, "01 전개도 올리기" 칸의 **레퍼런스 이미지 보고 모양 고르기**를 눌러 완성된 제품 이미지(실물 사진, 상세페이지 컷, 렌더 아무거나)를 넣어보세요. 위에 레퍼런스가, 아래에 전개도를 읽을 수 있는 방법들이 실제로 접힌 3D 박스 모양으로 나와요. 똑같이 생긴 걸 누르면 적용되고, 같은 전개도는 다음부터 그 모양으로 나와요. 전개도가 옆으로 눕혀 그려진 경우도 있어서, 전개도를 돌려서 읽은 후보("전개도 돌려 읽음")도 함께 보여줘요. 이미지는 브라우저 안에서만 쓰이고 어디에도 올라가지 않아요.

## AI 파일 준비

- **CPC 원화 관리**에서 해당 상품 원화를 **협력사용**(아웃라인 처리된 파일)으로 받아서 올리세요.
- AI 파일은 "PDF 호환 파일 만들기"가 켜진 상태로 저장된 것이어야 열려요.
- 칼선은 디자인과 다른 레이어에 두고, 레이어 이름에 "칼선", "도면", "규격", "cut" 중 하나를 넣으면 가장 정확해요.

## 사용한 오픈소스

[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 보세요.

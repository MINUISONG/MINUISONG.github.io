# Songmin's Personal Website

AI 연구자 지망생을 위한 개인 홈페이지 — **블로그 · CV · 추억 기록**.
빌드 도구 없이 순수 HTML/CSS/JS로 만들어, 그냥 열면 바로 동작합니다. 🌗 다크모드 포함.

## 구조
```
personal-website/
├── index.html        # About / 소개 / News
├── blog.html         # 글 목록
├── memories.html     # 추억 + 감사 기록 + 사진첩
├── posts/            # 블로그 글 (HTML 파일 하나 = 글 하나)
│   └── hello-world.html
└── assets/
    ├── css/style.css # 디자인 + 라이트/다크 테마
    ├── js/main.js    # 다크모드 토글 로직
    └── img/          # profile.jpg, memory1.jpg ... 여기에 사진 넣기
```

## 로컬에서 미리보기
```bash
cd ~/personal-website
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

## 내용 고치기
- **소개·관심분야·News** → `index.html`
- **새 글 쓰기** → `posts/hello-world.html` 복사 → 내용 수정 → `blog.html` 목록에 한 줄 추가
- **추억/사진** → `assets/img/`에 사진 넣고 `memories.html`의 `src` 경로 수정
- **CV** → PDF를 `assets/cv.pdf`로 저장하면 메뉴의 CV 링크가 동작
- **프로필 사진** → `assets/img/profile.jpg`

## 다크모드 (야간모드)
오른쪽 위 🌙/☀️ 버튼으로 전환됩니다. 선택은 브라우저에 저장되고,
처음 방문 시엔 사용자의 시스템 설정(다크/라이트)을 자동으로 따릅니다.

## GitHub Pages로 무료 배포하기
1. GitHub에 `<username>.github.io` 라는 이름의 public 저장소 생성
2. 이 폴더를 push:
   ```bash
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/<username>/<username>.github.io.git
   git branch -M main
   git push -u origin main
   ```
3. 몇 분 뒤 `https://<username>.github.io` 에서 사이트 확인
4. (선택) 본인 이름 도메인 연결 → Settings → Pages → Custom domain

> 나중에 논문 목록 자동화(BibTeX) 같은 학술 기능이 필요해지면
> [al-folio](https://github.com/alshedivat/al-folio) 템플릿으로 이주할 수 있습니다.

# yopig12.github.io

**머니로그 | 청년 지원금·생활 돈 정보** — GitHub Pages로 자동 발행되는 한국어 정적 블로그입니다.

- 라이브 주소: https://yopig12.github.io/
- 저장소: https://github.com/yopig12/yopig12.github.io
- 방식: 순수 HTML/CSS (빌드 도구·테마 없음, `.nojekyll` 포함 → 푸시 즉시 배포)

## 구조

```
.
├── index.html                 # 블로그 메인 (최신 글 카드 목록)
├── style.css                  # 공용 스타일 (모바일 반응형)
├── favicon.svg                # 파비콘
├── posts/
│   └── 2026-12-21-seoul-youth-ai-voucher.html   # 1호 글
├── sitemap.xml                # 사이트맵
├── robots.txt                 # 크롤링 허용 + 사이트맵 위치
├── .nojekyll                  # Jekyll 처리 없이 정적 파일 그대로 서빙
└── README.md
```

## 자동 발행 구조 (매일 아침)

GitHub Pages는 `main` 브랜치에 푸시된 내용을 자동으로 배포합니다. 새 글은 아래 순서로 추가합니다.

1. **새 글 파일 추가**: `posts/YYYY-MM-DD-슬러그.html`
   - `posts/2026-12-21-seoul-youth-ai-voucher.html`을 템플릿으로 복사해 제목·설명·본문·태그·canonical/OG/JSON-LD URL을 새 글에 맞게 수정
2. **메인 목록에 카드 추가**: `index.html`의 `<!-- POSTS:START -->` 바로 아래에 새 글 카드를 맨 위(최신 글)로 추가
   ```html
   <a class="post-card" href="/posts/YYYY-MM-DD-슬러그.html">
     <time class="post-card-date" datetime="YYYY-MM-DD">YYYY. M. D.</time>
     <span class="post-card-title">글 제목</span>
     <span class="post-card-excerpt">한두 줄 요약</span>
     <ul class="tag-row">
       <li class="tag">#태그</li>
     </ul>
   </a>
   ```
3. **사이트맵 갱신**: `sitemap.xml`의 `</urlset>` 앞에 새 글 `<url>` 추가
4. **커밋·푸시**
   ```bash
   git add -A
   git commit -m "post: YYYY-MM-DD 글 제목"
   git push
   ```
5. GitHub Pages가 1분 내외로 자동 배포합니다. (user site 저장소라 별도 Pages 설정이 필요 없습니다.)

## 참고

- 모든 글의 내용은 공식 발표 자료로 확인된 사실만 정리합니다.
- 로컬 클론 경로(워크스페이스): `/workspace/blog/yopig12.github.io`

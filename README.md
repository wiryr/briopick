# briopick 공식 홈페이지 · AEO·SEO 최적화 랜딩

GitHub Pages로 운영하는 `briopick` 공식 사이트입니다.

- 메인(홍보 랜딩): **https://wiryr.github.io/briopick/** — 네이버·카카오·당근 AEO·SEO 최적화 메시지 중심
- 무료 도구함: **https://wiryr.github.io/briopick/tools/** (예전 주소 `/tools.html`은 `/tools/`로 이동) — 메인 홈페이지에서는 링크를 빼 두었습니다. 주소는 그대로 살아 있습니다.

## 폴더 구성

```
deploy-briopick/
├── index.html              메인 홍보 랜딩 (히어로·3채널 전략·AEO·SEO·4주 프로세스·요금제·FAQ·QR)
├── tools/
│   └── index.html          무료 마케팅 도구함 (사진 세탁기 · 플레이스 문구 조합기)
├── tools.html              /tools/ 로 보내는 리다이렉트 (북마크·링크 호환)
├── assets/
│   └── briopick-kakao-qr.png   카카오톡 채널 QR 이미지
├── fonts/                  Pretendard 경량 서브셋 (사이트에 쓰인 글자만, 3종)
├── .nojekyll
└── README.md
```

## 문의 연결

주소와 전화번호는 사이트에 넣지 않습니다. 문의는 아래 두 곳으로만 받습니다.

- 카카오톡 채널: <https://pf.kakao.com/_uhFWX> (QR: `assets/briopick-kakao-qr.png`)
- 이메일: <acorn_oov@naver.com>

## 고칠 때

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 요금제·패키지 구성 | `index.html`의 `<div class="plans">` 블록 |
| 프로모션 문구 | `index.html`의 `<div class="promo ...">` 블록 |
| FAQ | `index.html`의 `<div class="faq" id="faqList">` |
| 카카오 링크 | 모든 `https://pf.kakao.com/_uhFWX` |
| 이메일 | 모든 `acorn_oov@naver.com` |
| 도구 화면 | `tools/index.html` |

> 글자를 새로 추가하면 `fonts/` 서브셋에 그 글자가 없어 기본 글꼴로 보일 수 있습니다.
> 이때는 원본 Pretendard TTF에서 `fontTools.subset --text-file=... --flavor=woff`로 다시 만들어 주세요.

## 배포

`main` 브랜치에 푸시하면 GitHub Pages가 30~90초 안에 반영합니다.

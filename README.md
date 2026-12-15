# iKKCU Studio

한국의 테크·IT & AI 크리에이터 잌쿠의 콘텐츠와 프로젝트를 소개하는 한국어 브랜드 페이지입니다. AI 기술 인사이트, 팟캐스트, 앱 개발, AI 음악 창작 활동을 연결합니다. 공개 파일은 `docs/`에 모았습니다. HTML과 CSS로 구성되어 빌드나 패키지 설치 없이 열 수 있습니다.

## 미리보기와 편집

브라우저에서 `docs/index.html`을 열거나, 프로젝트 폴더에서 다음 명령을 실행한 뒤 `http://127.0.0.1:8080`에 접속합니다.

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory docs
```

각 서브 사이트 소개와 링크는 `docs/index.html`의 `channels`, 자기소개는 `about` 영역에서 수정합니다. 디자인은 `docs/style.css`, 잌쿠 캐릭터와 웹용 커버는 `docs/assets/`에 있습니다.

## GitHub Pages 연결

1. 게시할 GitHub 저장소를 정하고 이 프로젝트를 `main` 브랜치에 올립니다. GitHub Free에서 운영할 경우 공개 저장소를 사용합니다.
2. 저장소의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택하고 `main`과 `/docs`를 지정합니다. 배포가 끝나면 **Visit site**에서 첫 화면과 네 채널 링크를 확인합니다. [GitHub Pages 게시 소스 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. GitHub 계정 또는 조직에서 도메인 소유권을 확인하고, 저장소 **Settings → Pages → Custom domain**에 `ikkcu.com`을 등록합니다. `docs/CNAME`에도 같은 주소를 넣어 두었습니다. [도메인 소유권 확인](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
4. 도메인 관리 업체에서 루트 도메인(`@`)의 기존 레코드를 기록하고, GitHub 공식 문서에 있는 Pages용 A 레코드 또는 지원되는 ALIAS/ANAME을 설정합니다. **www.ikkcu.com은 기존 티스토리 블로그 주소입니다.** 이 배포에서 변경할 DNS 대상은 루트 도메인입니다. [사용자 지정 도메인과 공식 DNS 값](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
5. DNS 확인과 인증서 발급이 완료되면 **Enforce HTTPS**를 켭니다. `https://ikkcu.com`에서 브랜드 페이지와 네 채널을 열어 보고, `https://www.ikkcu.com`에서도 기존 블로그 글이 열리는지 확인합니다.

## 디자인과 글꼴

화이트·블랙 기반의 에디토리얼 레이아웃입니다. Pretendard Variable v1.3.9 동적 서브셋을 jsDelivr에서 불러오며, 연결이 안 되면 시스템 한글 글꼴로 표시합니다. 프로덕트별 `--product-accent`와 `--product-tint` 변수로 독립적인 색상을 지정합니다.

히어로에는 생성한 작업실 이미지만 표시합니다. 본문은 블로그, GitHub, 팟캐스트, 음악 사이트 소개로 구성합니다. 개별 프로젝트와 작품의 상세 소개는 향후 별도 업데이트에서 추가할 예정입니다. AI 관련 홍보 문구는 사용하지 않으며, 공식 채널명인 TECH도 없는 AI라디오와 AiKKCU Music은 유지합니다.

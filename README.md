# AI 부트캠프 Moodle 운영 매뉴얼

Moodle로 AI 부트캠프를 만들고 운영하는 설계자·교사용 실무 매뉴얼입니다. Moodle 4.x/5.x의 공통 흐름을 기준으로 작성했으며, 실제 화면/메뉴/기능은 버전, 테마, 언어, 호스팅, 설치된 플러그인에 따라 다를 수 있습니다.

## 폴더 구조

```
moodle-bootcamp-manual/
├─ index.html
├─ 01-setup-admin.html
├─ 02-course-design.html
├─ 03-teacher-operations.html
├─ 04-enrollment-access.html
├─ 05-assessment-certificates.html
├─ 06-launch-checklist.html
├─ README.md
└─ assets/
   ├─ style.css
   ├─ favicon.svg
```

## 로컬에서 확인하기

폴더에서 정적 서버를 띄우고 브라우저로 `http://localhost:8000` 을 열면 됩니다.

```bash
cd moodle-bootcamp-manual
python3 -m http.server 8000
```

다른 포트/경로를 쓰거나, 이미 정적 서버를 운영 중이라면 해당 서버에 폴더를 그대로 배치해도 됩니다.

## nginx에 게시하기

이 폴더는 외부 CDN/JS 라이브러리 없이 동작하는 정적 사이트입니다. 폴더 전체를 웹 루트의 하위 경로로 복사하면 됩니다. 예시:

```bash
sudo mkdir -p /var/www/html/moodle-bootcamp-manual
sudo cp -r /path/to/moodle-bootcamp-manual/. /var/www/html/moodle-bootcamp-manual/
sudo chown -R www-data:www-data /var/www/html/moodle-bootcamp-manual
sudo chmod -R a+rX /var/www/html/moodle-bootcamp-manual
```

nginx 서버 블록 예시(경로/도메인은 환경에 맞게 수정):

```nginx
server {
    listen 80;
    server_name training.example.com;

    location /moodle-bootcamp-manual/ {
        alias /var/www/html/moodle-bootcamp-manual/;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

- `alias`와 `location`의 끝 슬래시/경로를 정확히 맞추세요. 루트(`/`)에 바로 게시하려면 서버 블록 구조를 별도로 조정해야 합니다.
- 운영에서는 HTTPS(인증서)와 접근 권한/로그인 필요 여부를 결정하세요. 이 매뉴얼 자체는 공개 문서지만, 내부에 개인정보/기관 자료를 추가하지 마세요.
- 정적 파일은 캐시 정책(예: `expires`)을 정할 수 있습니다. 수정 후 브라우저 캐시가 남으면 강력 새로고침/캐시 정책을 확인하세요.
- nginx 설정 변경 후 `nginx -t` 로 검사하고 reload 하세요. 운영 중 서비스 중단/복원 절차를 확인하세요.

## GitHub Pages에 게시하기

GitHub 저장소(`subokim/moodle-bootcamp-manual`)를 공개 저장소로 두고, 저장소 **Settings > Pages**에서:

- Source: **Deploy from a branch**
- Branch: **main**, Folder: **/ (root)**
- Save

후 `https://subokim.github.io/moodle-bootcamp-manual/` 에서 확인할 수 있습니다. 비공개 저장소의 Pages 사용 가능 여부는 GitHub 플랜/정책에 따라 다를 수 있습니다. 정적 사이트이므로 빌드 단계 없이 `index.html`이 루트에 있으면 됩니다. Jekyll 처리를 피하려면 저장소 루트에 빈 `.nojekyll` 파일을 두는 것이 좋습니다.

## 수정 방법

- 페이지 내용은 각 `*.html` 파일에서 수정합니다. 목차는 각 페이지의 `aside .sidenav`에 있습니다.
- 새 페이지를 추가하면 목차/푸터/링크를 함께 갱신하고 파일명은 ASCII로 유지하면 편합니다.
- 스타일/레이아웃은 `assets/style.css`에서 수정합니다. 인쇄용 스타일(`@media print`)도 포함되어 있습니다.
- `README.md`는 개발/배포용 메모입니다. 공개 웹에는 링크를 두지 않았습니다.

## 전제(기본안)

- 대상: 입문자 20~30명
- 기간: 6주, 자기주도 + 주 1회 라이브
- 역할: 사이트 관리자 1 + 교사 N
- 등록: 수동 등록(코호트 사용 가능)
- 평가/수료: 퀴즈/과제 + 수료 기준
- 수료증: 발급 가능(플러그인/호스팅에 따라 다름)
- 범위: 설치/사이트 설정은 요약, 코스 설계/운영은 상세

이 전제가 다르면 해당 부분만 바꾸면 됩니다. 특히 수료/평가 기준, 개인정보/동의, 접근성, 기관 인증/법률 요구는 별도로 검토하세요.

## 주의

이 문서는 일반적인 Moodle 구성 안내이며 법률/의료/금융/보안 자문이 아닙니다. 실제 운영 전에는 기관 정책, 개인정보/저작권/접근성 요구사항, 호스팅/플러그인 지원 범위를 확인하고 테스트 환경에서 검증하세요.
Blossom Life 홈페이지 2차 버전
=================================

파일
- index.html : 모바일 우선 픽셀풍 홈페이지
- firestore.rules : Firestore 보안 규칙 예시
- README.txt : 설치 안내

현재 포함
- 픽셀풍 서버 소개 페이지
- Discord 버튼 (초대 링크 교체 필요)
- 검색 및 카테고리 필터가 있는 도감
- 기기 내 임시 건의 게시판 (Firebase 설정 전)
- Firebase 연결 후 온라인 도감/건의 게시판
- Google 로그인 기반 관리자 편집 UI
- 관리자는 도감 항목 추가/수정/삭제 및 건의 상태 변경 가능

중요한 보안 안내
- Firebase를 연결하기 전에는 관리자 기능이 비활성화됩니다.
- ADMIN_EMAIL은 본인 관리자 Google 계정 이메일로 바꾸세요.
- firebaseConfig는 Firebase 프로젝트의 웹 앱 설정값으로 바꾸세요.
- 실제 권한은 HTML이 아니라 Firestore Security Rules가 강제합니다.
- 아래 firestore.rules의 YOUR_ADMIN_EMAIL@example.com도 본인 이메일로 바꾸세요.
- 공개 건의 게시판은 누구나 글을 올릴 수 있게 되므로 스팸/부적절한 글 가능성이 있습니다. 운영 전에는 신고/삭제 기능 또는 승인 대기 기능을 추가하는 것이 좋습니다.
- Firebase 공개 웹 설정의 apiKey는 일반적으로 비밀키가 아니지만, 보안은 반드시 Authentication과 Firestore Rules로 제한해야 합니다.
- 사이트에는 비밀번호, 실명, 전화번호, 집 주소 같은 개인정보를 수집하지 마세요.

A. GitHub Pages에 홈페이지 올리기 (휴대폰)
1. https://github.com 로그인
2. 새 Public 저장소를 blossom-life-site 로 생성
3. 저장소 > Add file > Upload files 로 index.html, firestore.rules, README.txt를 업로드
   또는 Create new file로 index.html을 만들고 내용을 붙여 넣기
4. Commit changes
5. Settings > Pages > Deploy from a branch > main > /(root) > Save
6. Pages 화면에서 공개 URL 확인

B. Firebase 온라인 기능 연결하기 (무료 사용량 한도 내)
1. https://console.firebase.google.com/ 에서 프로젝트 생성
2. 프로젝트 설정 > 내 앱 > 웹 앱 추가
3. 표시되는 firebaseConfig를 index.html 상단의 firebaseConfig 객체에 복사
4. Authentication > Sign-in method에서 Google 로그인 사용 설정
5. Authentication > Settings > Authorized domains에 GitHub Pages 도메인(예: 사용자명.github.io)을 추가
6. Firestore Database 생성
7. Firestore Rules에 firestore.rules의 내용을 붙여 넣고 게시
8. index.html의 ADMIN_EMAIL을 관리자 Google 계정 이메일로 변경
9. firestore.rules의 YOUR_ADMIN_EMAIL@example.com도 동일한 이메일로 변경
10. Discord 버튼의 discordInvite 값을 본인 서버 초대 링크로 교체
11. GitHub에 변경된 index.html을 다시 업로드/커밋
12. 홈페이지에서 Google 로그인 및 온라인 건의/도감 저장 테스트

C. Firestore 규칙
- 사용자는 건의만 등록하고, 기존 건의 글 수정/삭제는 못 하도록 설계
- 관리자만 도감 항목을 쓰거나 건의 상태를 수정/삭제할 수 있음
- 공개 읽기 데이터이므로 민감한 개인정보를 저장하지 마세요.
- 운영 전 Firebase 콘솔의 Rules Playground/에뮬레이터 등으로 권한을 테스트하세요.

D. 사용상 주의
- 무료 플랜에는 사용량/저장 용량/네트워크 제한이 있습니다. 트래픽이 커지면 비용 또는 제한이 발생할 수 있으니 Firebase 콘솔의 사용량을 확인하세요.
- Google 로그인 팝업은 브라우저 설정에 따라 막힐 수 있습니다. 그 경우 사이트를 새 탭에서 열고 팝업을 허용하거나 Firebase 인증 흐름을 수정해야 할 수 있습니다.
- GitHub Pages는 정적 호스팅입니다. Firebase가 온라인 저장 기능을 제공합니다.
- 초기 도감은 기획 예시입니다. 실제 서버에서 구현이 확정된 데이터만 정식 정보로 바꾸세요.

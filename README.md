# 연진's 카지노

블랙잭과 포커로 돈을 벌고, 카드팩을 까서 도감을 채우는 트럼프 카드 수집 게임이에요.

- 플레이: https://lotusloot.github.io/Card/
- 혼자 / AI / 사람(방 코드) / 친선전
- 익명으로 바로 시작(게스트도 랭킹 등록), 구글 로그인하면 기기 간 이어하기

## 파일

| 파일 | 내용 |
| --- | --- |
| `index.html` | 게임 전체 |
| `firebase-config.js` | Firebase 웹 앱 설정 |
| `database.rules.json` | Realtime Database 보안 규칙 (콘솔에 붙여 넣기) |

## 처음 한 번만 할 일

1. **GitHub Pages**: 저장소 Settings → Pages → Branch를 `main` / `(root)`로 저장
2. **Firebase Authentication**: 로그인 방법에서 익명, Google 사용 설정 → 설정 → 승인된 도메인에 `lotusloot.github.io` 추가
3. **Realtime Database**: 데이터베이스 만들기 (asia-southeast1) → 규칙 탭에 `database.rules.json` 내용 붙여 넣고 게시
4. 데이터베이스 주소가 `firebase-config.js`의 `databaseURL`과 같은지 확인

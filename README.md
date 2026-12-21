# gangdong-haneul · 하늘상담소 신청 창구

강동교회 내무부 **하늘상담소** 신청 창구.
대상 = 이번에 학생회(고3)에서 **청년회로 올라가는 인원 중 상담을 희망하는 사람**.

| 화면 | 주소 | 용도 |
|---|---|---|
| 신청 폼 | `index.html` | 본인이 작성 (공개 링크) |
| 관리 보드 | `admin.html` | 내무부 — 상담사 매칭·상태 관리 (구글 로그인 잠금) |

## 구조

- GitHub Pages(정적) + Firebase Realtime Database
- Firebase 프로젝트는 심방 신청(`gangdong-simbang`)과 **같은 프로젝트**를 쓰고,
  저장 경로만 다르다 → `counselRequests` (심방은 `visitationRequests`)
- 관리 보드는 허락된 구글 계정만 열린다(`admin.html` 의 `ALLOWED` 배열 + 서버 규칙 둘 다).

## 처음 한 번 해야 하는 것 — Firebase 규칙

Firebase Console → `gangdong-simbang` → Realtime Database → 규칙 에
`visitationRequests` 블록은 **그대로 두고** 아래 블록을 추가한다.

```json
"counselRequests": {
  ".read": "auth != null && (auth.token.email === 'soanqn144000@gmail.com' || auth.token.email === 'pmj00191027@gmail.com' || auth.token.email === 'keb5808@gmail.com' || auth.token.email === 'engdn3624@gmail.com')",
  ".write": "!data.exists() || (auth != null && (auth.token.email === 'soanqn144000@gmail.com' || auth.token.email === 'pmj00191027@gmail.com' || auth.token.email === 'keb5808@gmail.com' || auth.token.email === 'engdn3624@gmail.com'))",
  "$id": {
    ".write": "!data.exists() || (auth != null && (auth.token.email === 'soanqn144000@gmail.com' || auth.token.email === 'pmj00191027@gmail.com' || auth.token.email === 'keb5808@gmail.com' || auth.token.email === 'engdn3624@gmail.com'))"
  }
}
```

- 신청(새 글 쓰기)은 누구나, **읽기·수정·삭제는 허락된 계정만**.
- 상담사를 늘리거나 담당자가 바뀌면 `admin.html` 의 `ALLOWED` 와 이 규칙을 **같이** 고쳐야 한다.

## 접수 항목

기본(성명·성별·연락처·학생회 소속·등록구분·내년 진로·예배 출석) ·
상담 내용(주제 복수선택·요즘 힘든 점·듣고 싶은 것) ·
희망 조건(상담사 성별·상담 방식·가능 시간·소통 중인 사명자·비공개 요청).

관리 보드는 **예배가 흔들릴수록 / 마음·정서 주제일수록 / 비공개 요청일수록** 위로 올려 정렬한다.

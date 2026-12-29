# 협업 규칙

## 작업 순서

1. **Issues**에서 할 일을 등록하고 담당자를 지정합니다.
2. 최신 `main`에서 새 브랜치를 만듭니다.
3. 작업한 내용을 커밋하고 푸시합니다.
4. PR을 열고 팀원 1명 이상의 확인을 받은 뒤 병합합니다.

```bash
git switch main
git pull
git switch -c design/12-home-wireframe

git add .
git commit -m "design: 홈 와이어프레임 추가"
git push -u origin design/12-home-wireframe
```

## 브랜치 이름

`종류/이슈번호-작업내용` 형식으로, 영어 소문자와 하이픈을 사용합니다.

예: `docs/3-user-interview`, `design/12-home-wireframe`, `feat/20-main-page`

## 커밋 메시지

`종류: 작업 내용` 형식으로 씁니다. 브랜치와 같은 종류를 사용합니다.

| 종류 | 용도 |
| --- | --- |
| `docs` | 리서치, 기획, 회의록 |
| `design` | 시안, 프로토타입, 이미지 |
| `feat` | 기능 추가 |
| `fix` | 오류 수정 |
| `chore` | 설정, 정리 |

## 파일 규칙

- 파일 이름은 영어 소문자와 하이픈으로 씁니다. 예: `home-wireframe-v1.png`
- 회의록은 `docs/meetings/YYYY-MM-DD.md`로 저장합니다.
- 100MB가 넘는 파일은 GitHub에 올라가지 않습니다. 큰 영상·3D 원본은 외부 드라이브에 두고 링크를 남깁니다.
- 비밀번호, API 키, 인터뷰 참여자의 개인정보는 올리지 않습니다.

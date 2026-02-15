# Daily Enhancement Skill

AI 에이전트를 위한 자동 학습 및 업그레이드 시스템

## 개요

매일 OpenClaw 생태계, 커뮤니티, 관련 기술 트렌드를 자동으로 수집하고 분석해서 에이전트를 지속적으로 강화하는 스킬입니다.

## 기능

### 1. 자동 정보 수집
- **OpenClaw 공식:** GitHub releases, 문서 업데이트
- **ClawHub:** 새 스킬, 인기 스킬 트렌드
- **설치된 스킬:** Git remote와 비교해서 업데이트 확인
- **커뮤니티:** YouTube, Reddit, Twitter/X, Threads, Hacker News
- **관련 레포:** team-attention 등 관련 오픈소스

### 2. AI 기반 분석
- 새로운 기능/스킬 파악
- 에이전트 적용 가능성 판단
- 커뮤니티 피드백 & 트렌드 분석
- 우선순위 결정

### 3. 자동 문서화
- Enhancement Roadmap 업데이트
- Memory 업데이트 (베스트 프랙티스)
- Tools 메모 (새 스킬 사용법)

### 4. 스킬 관리
- **신규 스킬:** 유용한 스킬 발견 시 분석 보고서 작성
- **업데이트:** 설치된 스킬 버전 확인 (Git remote 비교)
- **승인 후 작업:** 사용자 승인 후 설치/업데이트

### 5. 일일 보고
- 텔레그램으로 요약 보고
- 새 발견, 완료 작업, 추천 액션

## 설치

### 1. 스킬 다운로드

```bash
cd ~/.openclaw/skills/
git clone https://github.com/[username]/daily-enhancement.git
# 또는 수동 복사
```

### 2. 크론 설정

#### 방법 A: 원클릭 프롬프트 (추천)

OpenClaw에 다음 프롬프트를 복사-붙여넣기:

```
~/.openclaw/skills/daily-enhancement/templates/cron-setup-prompt.txt 파일을 읽고 그대로 실행해줘.
```

#### 방법 B: 수동 설정

```bash
# 크론 템플릿 확인
cat ~/.openclaw/skills/daily-enhancement/templates/cron-job.json

# 수동으로 크론 생성
openclaw cron add --schedule '{"kind":"cron","expr":"0 9 * * *","tz":"Asia/Seoul"}' \
  --session-target isolated \
  --payload '{"kind":"agentTurn","message":"[프롬프트 내용]"}' \
  --delivery '{"mode":"announce"}'
```

## 사용법

### 크론 확인

```bash
openclaw cron list
```

### 즉시 실행 (테스트)

```bash
openclaw cron run [job-id]
```

### 비활성화/활성화

```bash
openclaw cron update [job-id] --enabled false
openclaw cron update [job-id] --enabled true
```

### 삭제

```bash
openclaw cron remove [job-id]
```

## 커스터마이징

### 수집 소스 추가/제거

`templates/cron-setup-prompt.txt` 편집:

```markdown
### G. Discord (추가 예시)

```bash
# Discord 서버 #announcements 채널 모니터링
# (Discord 스킬 필요)
```

### 실행 시간 변경

스케줄 수정:

```json
{
  "kind": "cron",
  "expr": "0 9 * * *",  // 매일 오전 9시 → "0 21 * * *" (오후 9시)
  "tz": "Asia/Seoul"
}
```

### 보고 채널 변경

`delivery` 설정:

```json
{
  "mode": "announce",
  "channel": "slack",  // telegram → slack
  "to": "#daily-updates"
}
```

## 파일 구조

```
daily-enhancement/
├── SKILL.md                          # 이 파일
├── README.md                         # 설치 가이드
├── EXAMPLES.md                       # 사용 예시
├── scripts/
│   ├── collect.sh                    # 정보 수집 스크립트
│   └── analyze-prompt.txt            # AI 분석 프롬프트
└── templates/
    ├── cron-setup-prompt.txt         # 원클릭 설정 프롬프트
    └── cron-job.json                 # 크론 JSON 템플릿
```

## 보안 주의사항

⚠️ **스킬 자동 설치는 비활성화됨**
- 유용한 스킬 발견 시 보고만 함
- 사용자 승인 후 수동 설치

⚠️ **문서 수정 전 백업**
- MEMORY.md, TOOLS.md 등 중요 파일 백업

⚠️ **API 호출 제한**
- GitHub API: 시간당 5000회 (인증 시)
- 기타 API: 각 서비스 제한 확인

## 트러블슈팅

### 크론이 실행 안 됨

```bash
# 크론 상태 확인
openclaw cron status

# 로그 확인
openclaw cron runs [job-id] --limit 5
```

### 보고가 안 옴

```bash
# 텔레그램 채널 설정 확인
openclaw config get

# delivery 설정 확인
openclaw cron list --json | jq '.[0].delivery'
```

### API 호출 에러

- GitHub API: Personal Access Token 확인
- ClawHub: 네트워크 연결 확인

## 라이선스

MIT License

## 기여

이슈, PR 환영합니다!

GitHub: [레포 URL]

## 참고

- OpenClaw 공식 문서: https://docs.openclaw.ai
- ClawHub: https://clawhub.com
- team-attention: https://github.com/team-attention

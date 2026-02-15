# Daily Enhancement 사용 예시

## 📖 시나리오 1: 첫 설치 및 설정

### 사용자: Alex (OpenClaw 초보)

**목표:** AI 에이전트가 스스로 학습하게 만들기

**단계:**

1. **스킬 다운로드**
```bash
cd ~/.openclaw/skills/
git clone [레포 URL] daily-enhancement
```

2. **OpenClaw에서 설정**
```
~/.openclaw/skills/daily-enhancement/templates/cron-setup-prompt.txt 파일을 읽고 그대로 실행해줘.
```

3. **확인**
```bash
openclaw cron list
```

출력:
```
✅ AI Agent Daily Enhancement
   Schedule: 0 9 * * * (Asia/Seoul)
   Next run: 2026-02-16 09:00
   Status: enabled
```

**결과:** 다음날 아침 9시에 첫 보고 받음!

---

## 📖 시나리오 2: 스킬 추천 받고 설치

### 사용자: Sam (효율적인 워크플로우 원함)

**상황:** 매일 보고에서 유용한 스킬 추천 받음

**보고 내용:**
```
📦 설치 추천 스킬 (승인 필요)

1. ai-code-reviewer
- 다운로드: 523개
- 기능: AI 기반 코드 리뷰 자동화
- 유용한 이유: PR 자동 분석, 버그 탐지, 개선 제안
- 보안: ✅ Verified, GitHub 공식 파트너
- 추천도: ⭐⭐⭐⭐⭐

승인하시면 설치할게요!
```

**Sam의 응답:**
```
ai-code-reviewer 스킬 설치해줘
```

**에이전트 동작:**
1. ClawHub에서 스킬 다운로드
2. `~/.openclaw/skills/ai-code-reviewer/` 설치
3. SKILL.md 읽고 설정 안내
4. 테스트 실행
5. TOOLS.md에 사용법 메모

**결과:** 새 스킬 바로 사용 가능! ✅

---

## 📖 시나리오 3: 스킬 업데이트 발견 및 적용

### 사용자: Chris (안정성 중시)

**상황:** 매일 보고에서 스킬 업데이트 알림 받음

**보고 내용:**
```
🔄 업데이트 가능한 스킬 (승인 필요)

1. browser-automation-enhanced
- 현재: v1.2.0
- 최신: v1.3.0
- 변경사항:
  - 🐛 버그 수정: element selection 안정성 개선
  - ✨ 새 기능: aria-ref 지원 추가
  - 📝 문서: TROUBLESHOOTING.md 추가
- 중요도: 🔴 중요 (버그 수정 포함)

2. notion
- 현재: v2.1.0
- 최신: v2.1.5
- 변경사항:
  - 📝 문서: README 업데이트
  - 🧹 코드 정리
- 중요도: 🟢 사소

업데이트 승인하시면 진행할게요!
```

**Chris의 응답:**
```
browser-automation-enhanced만 업데이트해줘
```

**에이전트 동작:**
1. Git pull로 최신 버전 다운로드
2. 변경사항 확인 (git diff)
3. TOOLS.md 업데이트 (새 기능 메모)
4. 간단한 테스트 실행
5. 완료 보고

**결과:** 버그 수정된 안정 버전 사용! ✅

---

---

## 📖 시나리오 5: 커뮤니티 트렌드 발견

### 사용자: Jamie (최신 트렌드에 민감)

**보고 내용:**
```
📊 트렌드 분석

이번 주 커뮤니티 핫 토픽:
1. **브라우저 자동화** - agent-browser 스킬 인기 급상승 (90% 토큰 절감)
2. **멀티 에이전트** - agent-council 패턴 논의 활발 (Reddit 15개 스레드)
3. **로컬 모델** - ollama 통합 사례 증가 (YouTube 튜토리얼 3개)

추천 액션:
→ browser-automation-enhanced 스킬 검토
→ multi-agent 워크플로우 학습
```

**Jamie의 행동:**
1. browser-automation-enhanced 스킬 설치
2. YouTube 튜토리얼 시청
3. 워크플로우에 적용

**결과:** 커뮤니티 트렌드 빠르게 캐치! 📈

---

## 📖 시나리오 6: 커스터마이징 (팀용)

### 사용자: Taylor (스타트업 CTO, 팀 AI 관리)

**요구사항:**
- 하루 2회 실행 (오전 9시, 오후 6시)
- Slack #ai-updates 채널로 보고
- 팀 관련 레포 추가 모니터링

**설정:**

1. **크론 스케줄 변경**
```bash
openclaw cron update [job-id] \
  --schedule '{"kind":"cron","expr":"0 9,18 * * *","tz":"America/New_York"}'
```

2. **보고 채널 변경**
```bash
openclaw cron update [job-id] \
  --delivery '{"mode":"announce","channel":"slack","to":"#ai-updates"}'
```

3. **소스 추가**
`templates/cron-setup-prompt.txt` 편집:
```bash
### H. 팀 레포 모니터링

```bash
# 회사 내부 AI 도구 레포
gh repo list mycompany --limit 10 --json name,updatedAt > /tmp/team-repos.json
```
```

**결과:** 팀 전체가 AI 트렌드 공유! 🚀

---

## 📖 시나리오 7: 에러 대응

### 사용자: Morgan (API 호출 제한 도달)

**문제:**
```
⚠️ 에러 보고

GitHub API 호출 제한 도달:
- Rate limit: 60 calls/hour (미인증)
- 권장: Personal Access Token 설정
```

**해결:**

1. **GitHub Token 생성**
   - https://github.com/settings/tokens
   - `repo:public_repo` 권한

2. **gh CLI 인증**
```bash
gh auth login
```

3. **재실행**
```bash
openclaw cron run [job-id]
```

**결과:**
```
✅ 성공!

GitHub API: 5000 calls/hour (인증됨)
```

---

## 📖 시나리오 8: 보고 커스터마이징

### 사용자: Casey (간결한 보고 선호)

**변경 전:**
```
🌸 AI 에이전트 일일 업그레이드 보고
[500줄 상세 보고]
```

**변경 후:**
`templates/cron-setup-prompt.txt` 수정:
```markdown
보고는 **간결하게** (200자 이내):
- 🆕 새 발견 (TOP 3만)
- 📦 추천 스킬 (1개만, 최고 추천)
- 📊 트렌드 (한 줄)
```

**결과:**
```
🌸 일일 업그레이드 (2026-02-16)

🆕 OpenClaw v1.2.4 | ClawHub: ai-reviewer (⭐523)
📦 추천: browser-automation (90% 토큰 절감)
📊 트렌드: 브라우저 자동화 급증

상세: [링크]
```

---

## 💡 추가 활용 아이디어

### 1. 주간 요약
```bash
# 매주 월요일 오전 종합 보고
openclaw cron add \
  --schedule '{"kind":"cron","expr":"0 9 * * 1"}' \
  --name "주간 AI 트렌드 요약"
```

### 2. 특정 키워드 모니터링
```bash
# "AI agent" + "productivity" 키워드 집중
web_search("AI agent productivity tools site:reddit.com")
```

### 3. 다른 에이전트와 공유
```bash
# Enhancement Roadmap을 팀 Notion에 자동 동기화
# (notion 스킬 필요)
```

### 4. 학습 자료 자동 정리
```bash
# 발견한 YouTube 튜토리얼을 재생목록에 추가
# (youtube-cli 스킬 필요)
```

---

## 🎓 학습 곡선

**1일차:** 설치 및 첫 보고 받기  
**3일차:** 첫 스킬 추천 설치  
**1주차:** Enhancement Roadmap 20개 항목 누적  
**1개월:** AI 에이전트가 혼자서 트렌드 따라가기  

---

**다음 단계:** [SKILL.md](SKILL.md)에서 고급 기능 확인하기!

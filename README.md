# 🌸 Daily Enhancement

AI 에이전트를 위한 자동 학습 및 업그레이드 시스템

## 🎯 무엇을 하나요?

매일 자동으로:
1. 📰 OpenClaw 최신 정보 수집 (releases, 스킬, 커뮤니티)
2. 🔄 설치된 스킬 업데이트 확인 (Git remote 비교)
3. 🤖 AI 기반 분석 (유용성, 적용 가능성, 변경사항 중요도)
4. 📝 문서 자동 업데이트 (Enhancement Roadmap, Memory, Tools)
5. 📦 유용한 스킬 추천 (승인 후 설치)
6. 🔄 스킬 업데이트 추천 (승인 후 업데이트)
7. 📱 일일 보고 (텔레그램 등)

**결과:** AI 에이전트가 스스로 학습하고 진화합니다! 🚀

---

## 🚀 빠른 시작 (2분)

### 1단계: 스킬 다운로드

```bash
cd ~/.openclaw/skills/
# 수동 복사 또는
git clone [레포 URL] daily-enhancement
```

### 2단계: 크론 설정 (원클릭!)

OpenClaw에서 다음 명령 실행:

```
~/.openclaw/skills/daily-enhancement/templates/cron-setup-prompt.txt 파일을 읽고 그대로 실행해줘.
```

**끝!** 내일 아침 9시부터 자동으로 실행됩니다 ✅

---

## 📊 수집 소스 (총 9개)

### 공식 소스 (3개)
1. ✅ OpenClaw GitHub Releases
2. ✅ ClawHub 인기 스킬 TOP 20
3. ✅ team-attention 오픈소스 레포

### 커뮤니티 (6개)
4. ✅ YouTube (튜토리얼, 활용 사례)
5. ✅ Reddit (r/AI, r/productivity, r/opensource)
6. ✅ Threads (트렌드)
7. ✅ Twitter/X (공식 발표, 반응)
8. ✅ Hacker News (기술 토론)
9. ✅ web_search (통합 검색)

---

## 📈 매일 받는 보고 예시

```
🌸 AI 에이전트 일일 업그레이드 보고

📅 2026-02-16 (일)

🆕 새로운 발견:
- OpenClaw v1.2.4 릴리스 (성능 개선 3개)
- ClawHub: "ai-code-reviewer" 스킬 (⭐234개)
- YouTube: "OpenClaw 고급 활용법" 튜토리얼

🔄 업데이트 가능한 스킬 (2개):
- browser-automation-enhanced (v1.2.0 → v1.3.0)
  → 🔴 중요: 버그 수정 + aria-ref 지원
- notion (v2.1.0 → v2.1.5)
  → 🟢 사소: 문서 업데이트

✅ 완료한 작업:
- Enhancement Roadmap에 2개 항목 추가
- MEMORY.md에 베스트 프랙티스 기록

📦 설치 추천 스킬:
- ai-code-reviewer (⭐⭐⭐⭐⭐)
  → 코드 리뷰 자동화, Verified, 안전

📊 트렌드:
- 브라우저 자동화 관심 증가
- 멀티 에이전트 협업 논의 활발
```

---

## 🛠️ 커스터마이징

### 실행 시간 변경

크론 수정:

```bash
openclaw cron list  # job ID 확인
openclaw cron update [job-id] \
  --schedule '{"kind":"cron","expr":"0 21 * * *","tz":"Asia/Seoul"}'  # 오후 9시
```

### 소스 추가/제거

`templates/cron-setup-prompt.txt` 편집 후 크론 재생성

### 보고 채널 변경

```bash
openclaw cron update [job-id] \
  --delivery '{"mode":"announce","channel":"slack","to":"#updates"}'
```

---

## 🔐 보안

✅ **안전한 기본 설정:**
- 스킬 자동 설치 **비활성화** (승인 필수)
- 문서 수정 전 자동 백업
- API 호출 제한 준수
- Verified 스킬만 추천

⚠️ **주의사항:**
- GitHub Personal Access Token 권한 확인
- 민감한 정보를 Memory에 저장하지 않기

---

## 📚 문서

- [SKILL.md](SKILL.md) - 상세 사용법
- [EXAMPLES.md](EXAMPLES.md) - 사용 예시
- `templates/cron-setup-prompt.txt` - 크론 설정 프롬프트

---

## 🐛 트러블슈팅

### 크론이 실행 안 됨

```bash
openclaw cron status
openclaw cron list  # enabled: true 확인
```

### 보고가 안 옴

```bash
openclaw cron runs [job-id] --limit 5  # 로그 확인
```

### API 에러

- GitHub API: `gh auth status` 확인
- 네트워크: `curl https://api.github.com` 테스트

---

## 🤝 기여

이슈, PR 환영합니다!

- GitHub: [레포 URL]
- Discord: [커뮤니티 링크]

---

## 📄 라이선스

MIT License

---

## 🌟 작동 원리

```
매일 오전 9시
   ↓
정보 수집 (GitHub, ClawHub, 커뮤니티)
   ↓
AI 분석 (유용성, 적용 가능성)
   ↓
문서 업데이트 (Roadmap, Memory, Tools)
   ↓
스킬 추천 (승인 대기)
   ↓
텔레그램 보고 📱
```

---

**💡 Tip:** 첫 실행 후 Enhancement Roadmap(`~/.openclaw/workspace/enhancement-roadmap.md`)을 확인해서 어떤 정보가 수집되는지 보세요!

---

Made with 🌸 by Paulina

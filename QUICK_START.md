# 🚀 Daily Enhancement - 1분 설치

AI 에이전트가 매일 스스로 학습하고 진화하게 만들기!

---

## 📦 설치 (1분)

### 1단계: 스킬 다운로드

```bash
cd ~/.openclaw/skills/
# 수동 복사 또는
git clone [레포 URL] daily-enhancement
```

### 2단계: OpenClaw에서 설치

다음 프롬프트를 **복사-붙여넣기**:

```
~/.openclaw/skills/daily-enhancement/install-prompt.txt 파일을 읽고 실행해줘
```

**끝!** ✅

---

## 🎯 무엇을 하나요?

매일 자동으로:
- 📰 OpenClaw 최신 정보 수집 (releases, 스킬, 커뮤니티)
- 🤖 AI 기반 분석 및 문서 업데이트
- 📦 유용한 스킬 추천
- 📱 일일 보고 (텔레그램 등)

---

## 📱 보고 예시

```
🌸 AI 에이전트 일일 업그레이드 보고

📅 2026-02-16 (일)

🆕 새로운 발견:
- OpenClaw v1.2.4 릴리스
- ClawHub: "ai-code-reviewer" 스킬 (⭐234개)
- YouTube: OpenClaw 고급 활용법

📦 설치 추천 스킬:
- ai-code-reviewer (⭐⭐⭐⭐⭐)

📊 트렌드:
- 브라우저 자동화 인기 급상승
```

---

## 🛠️ 커스터마이징

### 실행 시간 변경 (오후 9시)

```bash
openclaw cron update [job-id] \
  --schedule '{"kind":"cron","expr":"0 21 * * *"}'
```

### Slack으로 보고

```bash
openclaw cron update [job-id] \
  --delivery '{"mode":"announce","channel":"slack","to":"#updates"}'
```

---

## 📚 더 알아보기

- [README.md](README.md) - 상세 설명
- [SKILL.md](SKILL.md) - 사용법
- [EXAMPLES.md](EXAMPLES.md) - 사용 예시

---

## 💡 Pro Tip

첫 실행 후 `~/.openclaw/workspace/enhancement-roadmap.md` 파일을 확인해보세요. AI가 어떤 정보를 수집했는지 볼 수 있어요!

---

Made with 🌸 by Paulina

**GitHub:** [레포 URL]  
**ClawHub:** [스킬 URL]  
**문의:** [이슈 트래커]

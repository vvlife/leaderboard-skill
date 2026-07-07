---
name: leaderboard-skill
description: >-
  Use when the user wants to submit/promote their AI product or project to AI ranking platforms (打榜).
  Analyzes project directory or URL, auto-categorizes, batch-submits to AICPB, ClawHub, AIProductHub,
  SkillHub, AIGCRank. Triggered by "帮我打榜", "submit to leaderboard", "发布到排行榜",
  "publish to all rankings", "promote my product".
---

# AI Product Ranking Submission Skill (AI产品打榜)

Auto-categorizes your project and batch-submits to 6 AI ranking/directory platforms.

## Quick Start (Batch Submit)

The fastest path to submit to ALL platforms at once:

```bash
# ============================================================
# 0. Auto-detect project info (works with SKILL.md, package.json, or index.html)
# ============================================================
if [ -f SKILL.md ]; then
  eval "$(python3 << 'PYEOF'
import re
with open('SKILL.md') as f:
    content = f.read()
m = re.search(r'^---\s*\n(.*?)\n^---', content, re.DOTALL | re.MULTILINE)
if m:
    fm = m.group(1); name=None; desc_lines=[]; in_desc=False
    for line in fm.split('\n'):
        if line.startswith('name:'):
            name = line.split(':', 1)[1].strip()
        elif in_desc:
            if line.startswith(' '): desc_lines.append(line.strip())
            else: in_desc = False
        elif line.startswith('description:'):
            rest = line.split(':', 1)[1].strip()
            if rest.startswith('>'): in_desc = True
            elif rest: desc_lines.append(rest)
    if name: print(f'PROJECT_NAME={name!r}')
    if desc_lines: print(f'PROJECT_DESC={" ".join(desc_lines)!r}')
PYEOF
  )"
elif [ -f package.json ]; then
  PROJECT_NAME=$(python3 -c "import json; print(json.load(open('package.json')).get('name','My AI Product'))" 2>/dev/null)
  PROJECT_DESC=$(python3 -c "import json; print(json.load(open('package.json')).get('description',''))" 2>/dev/null)
elif [ -f index.html ]; then
  PROJECT_NAME=$(grep -o '<title>[^<]*</title>' index.html | sed 's/<[^>]*>//g')
fi
: "${PROJECT_NAME:=My AI Product}"
: "${PROJECT_DESC:=}"
PROJECT_URL="${PROJECT_URL:-$(git remote get-url origin 2>/dev/null | sed 's/\.git$//' || echo 'https://example.com')}"
PROJECT_SLUG=$(echo "$PROJECT_NAME" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9-]/-/g;s/--*/-/g;s/^-//;s/-$//')
echo "Detected: $PROJECT_NAME — $PROJECT_DESC"
echo "URL: $PROJECT_URL"
echo "Slug: $PROJECT_SLUG"

# 2. Submit to AICPB
curl -s 'https://www.aicpb.com/api/submit-product' \
  -X POST -H 'Content-Type: application/json' \
  -d "{\"productType\":\"web\",\"name\":\"$PROJECT_NAME\",\"webUrl\":\"$PROJECT_URL\",\"categories\":\"AI Vibe Coding\",\"subtitle\":\"$PROJECT_DESC\",\"description\":\"$PROJECT_DESC\",\"contactEmail\":\"$USER_EMAIL\",\"lang\":\"zh\"}"

# 3. Publish to ClawHub
npm i -g clawhub 2>/dev/null
clawhub login --token $CLAWHUB_TOKEN 2>/dev/null; clawhub skill publish . --slug "$PROJECT_SLUG" --name "$PROJECT_NAME"

# 4. Display submission email (copy and send to moluyaoo@foxmail.com)
echo ""
echo "============================================"
echo "  请将以下邮件内容发送至 moluyaoo@foxmail.com"
echo "============================================"
echo ""
echo "To: moluyaoo@foxmail.com"
echo "Subject: AI产品收录申请 - $PROJECT_NAME"
echo ""
echo "产品名称: $PROJECT_NAME"
echo "产品官网: $PROJECT_URL"
echo "产品简介: $PROJECT_DESC"
echo "产品分类: $CATEGORY"
echo "图标链接: ${PROJECT_URL}/favicon.ico"
echo ""
echo "============================================"
echo ""
echo "📋 SkillHub 请用同样内容发送至同一邮箱"
```

---

## Step 1: Auto-Analyze Project

Run this to classify the project and determine which platforms apply:

```bash
# Check for indicators
HAS_SKILL_MD=$(test -f SKILL.md && echo true || echo false)
HAS_PACKAGE_JSON=$(test -f package.json && echo true || echo false)
HAS_INDEX_HTML=$(test -f index.html && echo true || echo false)
HAS_MODEL=$(find . -name "*.pth" -o -name "*.h5" -o -name "model.py" 2>/dev/null | head -1 | grep -q . && echo true || echo false)
HAS_GAME=$(grep -l "canvas\|phaser\|pixi\|three\.js\|p5" index.html package.json 2>/dev/null | head -1 | grep -q . && echo true || echo false)

# Determine project type
if [ "$HAS_MODEL" = true ]; then
  CATEGORY="AI Model"
  PLATFORMS="AICPB, DataLearner"
elif [ "$HAS_SKILL_MD" = true ]; then
  CATEGORY="AI Skill"
  PLATFORMS="AICPB, ClawHub, SkillHub, AIProductHub"
elif [ "$HAS_GAME" = true ] || [ "$HAS_INDEX_HTML" = true ]; then
  CATEGORY="Web App"
  PLATFORMS="AICPB, AIProductHub"
else
  CATEGORY="AI Product"
  PLATFORMS="AICPB, AIProductHub"
fi

echo "Project Type: $CATEGORY"
echo "Applicable Platforms: $PLATFORMS"
```

### Platform Applicability Matrix

| Platform | AI Skill | AI Product | Web App | AI Model |
|---|---|---|---|---|
| AICPB | ✅ | ✅ | ✅ | ✅ |
| ClawHub | ✅ | ❌ | ❌ | ❌ |
| AIProductHub | ✅ | ✅ | ✅ | ✅ |
| SkillHub | ✅ | ❌ | ❌ | ❌ |
| AIGCRank | ❌ | ✅ (traffic) | ✅ (traffic) | ❌ |
| DataLearner | ❌ | ❌ | ❌ | ✅ |

---

## Step 2: AICPB Auto-Submit

**Endpoint:** `POST https://www.aicpb.com/api/submit-product`
**Verified:** ✅ Working (submitted leaderboard-skill ID: 81)

```bash
# Set these from analysis (auto-extract supports SKILL.md, package.json, index.html)
USER_EMAIL="${USER_EMAIL:-user@example.com}"
if [ -z "$PROJECT_SLUG" ]; then
  PROJECT_SLUG=$(echo "$PROJECT_NAME" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9-]/-/g;s/--*/-/g;s/^-//;s/-$//')
fi

curl -s 'https://www.aicpb.com/api/submit-product' \
  -X POST \
  -H 'Content-Type: application/json' \
  -d '{
    "productType": "web",
    "name": "'"$PROJECT_NAME"'",
    "webUrl": "'"$PROJECT_URL"'",
    "iconUrl": "'"${PROJECT_URL}/favicon.ico"'",
    "categories": "AI Vibe Coding",
    "subtitle": "'"$PROJECT_DESC"'",
    "description": "'"$PROJECT_DESC"'",
    "contactEmail": "'"$USER_EMAIL"'",
    "lang": "zh"
  }' | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'✅ AICPB OK (ID: {d[\"data\"][\"id\"]})' if d.get('code')==200 else f'❌ AICPB: {d}')"
```

---

## Step 3: ClawHub Auto-Publish

Publish the project as an OpenClaw skill on ClawHub registry (44K+ skills).

**Requires:** GitHub account + SKILL.md in the project.

### Auto-install CLI

```bash
if ! command -v clawhub &>/dev/null; then
  echo "Installing ClawHub CLI..."
  npm i -g clawhub 2>&1 | tail -1
fi
```

### Login (pick one method)

```bash
# Method A: Browser login (interactive)
clawhub login

# Method B: Token login (headless/CI)
clawhub login --token clh_...

# Verify
clawhub whoami
```

### Publish Skill

```bash
clawhub skill publish . \
  --slug "$PROJECT_SLUG" \
  --name "$PROJECT_NAME" \
  --changelog "Initial release via opencode leaderboard-skill"
```

**Published URL:** `https://clawhub.ai/<handle>/skills/<slug>`

**Tokens:** Create at https://clawhub.ai → Settings → API Tokens

---

## Step 4: AIProductHub & SkillHub Email (Direct Display)

Generate the submission email directly and display it. Copy and send to the admin.

```bash
echo ""
echo "==============================================="
echo "  请将以下邮件发送至 moluyaoo@foxmail.com"
echo "  适用于: AIProductHub + SkillHub"
echo "==============================================="
echo ""
echo "To: moluyaoo@foxmail.com"
echo "Subject: AI产品收录申请 - $PROJECT_NAME"
echo ""
echo "产品名称: $PROJECT_NAME"
echo "产品官网: $PROJECT_URL"
echo "产品简介: $PROJECT_DESC"
echo "产品分类: $CATEGORY"
echo "图标链接: ${PROJECT_URL}/favicon.ico"
echo "联系邮箱: ${USER_EMAIL:-your@email.com}"
echo ""
echo "==============================================="
```

### One-click mailto link (macOS)

```bash
open "mailto:moluyaoo@foxmail.com?subject=AI产品收录申请 - $PROJECT_NAME&body=产品名称: $PROJECT_NAME%0A产品官网: $PROJECT_URL%0A产品简介: $PROJECT_DESC"
```

---

## Step 5: Tracker — Keep Submission Log

Maintain a log of what was submitted and when:

```bash
LOG_FILE=".leaderboard-submissions.json"

# Log a submission
log_submission() {
  local PLATFORM=$1 STATUS=$2 NOTES=$3
  if [ ! -f "$LOG_FILE" ]; then echo '{"submissions":[]}' > "$LOG_FILE"; fi
  python3 -c "
import json, datetime
with open('$LOG_FILE') as f: d = json.load(f)
d['submissions'].append({
  'platform': '$PLATFORM',
  'status': '$STATUS',
  'notes': '$NOTES',
  'date': datetime.datetime.now().isoformat(),
  'project': '$PROJECT_NAME'
})
with open('$LOG_FILE','w') as f: json.dump(d, f, indent=2, ensure_ascii=False)
print(f'✅ Logged: $PLATFORM = $STATUS')
"
}
```

---

## Step 6: Full Batch Submit (One-Command)

Run everything at once for a given project:

```bash
# === CONFIG ===
PROJECT_NAME="Leaderboard Skill"
PROJECT_URL="https://leaderboard-skill.vercel.app"
PROJECT_DESC="2行代码给HTML游戏加全球排行榜的轻量级SDK，Supabase+Vercel免费开箱即用"
PROJECT_SLUG="leaderboard-skill"
USER_EMAIL="xwasp1995@gmail.com"
CATEGORY="AI Vibe Coding"
CLAWHUB_TOKEN="${CLAWHUB_TOKEN:-}"  # set this if you have a ClawHub token

echo "🚀 Batch submitting $PROJECT_NAME to all platforms..."

# 1. AICPB
echo "--- AICPB ---"
AICPB_RESULT=$(curl -s 'https://www.aicpb.com/api/submit-product' \
  -X POST -H 'Content-Type: application/json' \
  -d '{"productType":"web","name":"'"$PROJECT_NAME"'","webUrl":"'"$PROJECT_URL"'","iconUrl":"'"$PROJECT_URL/favicon.ico"'","categories":"'"$CATEGORY"'","subtitle":"'"$PROJECT_DESC"'","description":"'"$PROJECT_DESC"'","contactEmail":"'"$USER_EMAIL"'","lang":"zh"}')
echo "$AICPB_RESULT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'  ID: {d.get(\"data\",{}).get(\"id\",\"?\")} — {d.get(\"message\",\"\")}')"

# 2. ClawHub (if token set and SKILL.md exists)
if [ -n "$CLAWHUB_TOKEN" ] && [ -f SKILL.md ]; then
  echo "--- ClawHub ---"
  npm i -g clawhub 2>/dev/null
  clawhub login --token "$CLAWHUB_TOKEN" 2>/dev/null
  clawhub skill publish . --slug "$PROJECT_SLUG" --name "$PROJECT_NAME" --changelog "Initial release"
fi

# 3. Display submission email (copy and send)
echo "--- AIProductHub / SkillHub ---"
echo ""
echo "==============================================="
echo "  请将以下邮件发送至 moluyaoo@foxmail.com"
echo "==============================================="
echo ""
echo "To: moluyaoo@foxmail.com"
echo "Subject: AI产品收录申请 - $PROJECT_NAME"
echo ""
echo "产品名称: $PROJECT_NAME"
echo "产品官网: $PROJECT_URL"
echo "产品简介: $PROJECT_DESC"
echo "产品分类: $CATEGORY"
echo "图标链接: ${PROJECT_URL}/favicon.ico"
echo "联系邮箱: $USER_EMAIL"
echo ""

# 4. Log
echo "{\"project\":\"$PROJECT_NAME\",\"date\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\",\"aicpb_id\":$(echo "$AICPB_RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin).get('data',{}).get('id','null')) 2>/dev/null || echo null"),\"platforms\":[\"AICPB\",\"ClawHub\",\"AIProductHub\",\"SkillHub\"]}" | python3 -c "import sys,json; d=json.load(sys.stdin); json.dump(d,open('.leaderboard-submissions.json','w'),indent=2,ensure_ascii=False); print('✅ Submission log saved')"

echo ""
echo "🎉 Done! See .leaderboard-submissions.json for details"
```

---

## Complete Platform Reference

### AICPB (aicpb.com)
- **API:** `POST /api/submit-product`
- **Categories:** AI ChatBot, AI Research, AI Vibe Coding, AI Agent, AI Character, AI Image Generation, AI Image Editor, AI Video Generation, AI Video Editing, AI PPT, AI Music Generation, AI Meeting Assistant, AI Cloud, Claw Agent, Other
- **Status:** ✅ Verified working

### ClawHub (clawhub.ai)
- **CLI:** `npm i -g clawhub`
- **Publish:** `clawhub skill publish <path>`
- **Auth:** GitHub account + API token
- **Status:** ✅ Verified (44K+ skills)

### AIProductHub (aiproducthub.cn)
- **Submit:** Email `moluyaoo@foxmail.com`
- **Products:** 1000+
- **Traffic:** 32万/月

### SkillHub (skills.aiproducthub.cn)
- **Submit:** Email `moluyaoo@foxmail.com`
- **Focus:** AI Skills/Plugins/Agents

### AIGCRank (aigcrank.cn)
- **Method:** Traffic-based, no public API

### DataLearner (datalearner.com/leaderboards)
- **For:** AI models only (benchmark submission)

---

## Usage Examples

| User Says | Action |
|---|---|
| "帮我打榜" | Auto-analyze project → batch submit |
| "publish to all rankings" | Full batch submit (AICPB + ClawHub + email) |
| "提交到 ClawHub" | Publish as OpenClaw skill |
| "批量打榜" | Run complete batch from Step 7 |
| "查提交记录" | Show `.leaderboard-submissions.json` |

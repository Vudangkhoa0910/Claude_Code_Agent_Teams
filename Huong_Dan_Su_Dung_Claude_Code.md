# 🚀 HƯỚNG DẪN SỬ DỤNG CLAUDE CODE - TỪ CƠ BẢN ĐẾN NÂNG CAO

> **Gói đăng ký:** Pro $20/tháng  
> **Phiên bản đã cài:** 2.1.37  
> **Hệ điều hành:** macOS  
> **Ngày tạo:** 8/2/2026

---

## 📋 MỤC LỤC

1. [Xác Nhận Cài Đặt & Đăng Nhập](#1-xác-nhận-cài-đặt--đăng-nhập)
2. [Lệnh Cơ Bản Cần Biết](#2-lệnh-cơ-bản-cần-biết)
3. [Bắt Đầu Sử Dụng - Từng Bước](#3-bắt-đầu-sử-dụng---từng-bước)
4. [Thiết Lập Dự Án Với CLAUDE.md](#4-thiết-lập-dự-án-với-claudemd)
5. [Workflows Hàng Ngày](#5-workflows-hàng-ngày)
6. [Plan Mode - Lên Kế Hoạch An Toàn](#6-plan-mode---lên-kế-hoạch-an-toàn)
7. [Kỹ Thuật Prompt Hiệu Quả](#7-kỹ-thuật-prompt-hiệu-quả)
8. [Quản Lý Sessions](#8-quản-lý-sessions)
9. [Subagents & Agent Teams](#9-subagents--agent-teams)
10. [Skills - Tạo Kỹ Năng Riêng](#10-skills---tạo-kỹ-năng-riêng)
11. [MCP - Kết Nối Công Cụ Bên Ngoài](#11-mcp---kết-nối-công-cụ-bên-ngoài)
12. [Hooks - Tự Động Hóa](#12-hooks---tự-động-hóa)
13. [Tích Hợp IDE (VS Code & JetBrains)](#13-tích-hợp-ide-vs-code--jetbrains)
14. [Headless Mode & CI/CD](#14-headless-mode--cicd)
15. [Mẹo Tối Ưu Chi Phí & Hiệu Suất](#15-mẹo-tối-ưu-chi-phí--hiệu-suất)
16. [Lỗi Thường Gặp & Cách Khắc Phục](#16-lỗi-thường-gặp--cách-khắc-phục)
17. [Checklist Setup Cho Team Mới](#17-checklist-setup-cho-team-mới)

---

## 1. XÁC NHẬN CÀI ĐẶT & ĐĂNG NHẬP

### ✅ Kiểm tra cài đặt

```bash
# Kiểm tra Claude Code đã cài chưa
which claude

# Kiểm tra phiên bản
claude --version
```

### ✅ Đăng nhập lần đầu

```bash
# Mở terminal, chạy lệnh:
claude

# Hoặc nếu cần đăng nhập lại:
/login
```

**Khi chạy `claude` lần đầu:**
1. Trình duyệt tự mở trang đăng nhập
2. Đăng nhập bằng tài khoản Pro ($20/tháng) của bạn
3. Xác nhận ủy quyền
4. Quay lại terminal → Sẵn sàng sử dụng!

**Credentials được lưu tự động** - không cần đăng nhập lại.

### ✅ Cập nhật tự động

Claude Code native install **tự động cập nhật** ở background. Nếu muốn cập nhật thủ công:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

---

## 2. LỆNH CƠ BẢN CẦN BIẾT

### 🔧 Lệnh khởi động

| Lệnh | Công dụng | Ví dụ |
|-------|-----------|-------|
| `claude` | Mở interactive mode | `claude` |
| `claude "task"` | Chạy 1 task cụ thể | `claude "fix the build error"` |
| `claude -p "query"` | Chạy query rồi thoát (headless) | `claude -p "explain this function"` |
| `claude -c` | Tiếp tục conversation gần nhất | `claude -c` |
| `claude -r` | Resume conversation cũ | `claude -r` |
| `claude commit` | Tạo Git commit | `claude commit` |

### 🔧 Lệnh trong session (bắt đầu bằng `/`)

| Lệnh | Công dụng |
|-------|-----------|
| `/help` | Xem tất cả lệnh |
| `/clear` | Xóa context hiện tại (RẤT QUAN TRỌNG!) |
| `/compact` | Tóm tắt context để giải phóng bộ nhớ |
| `/compact Focus on API changes` | Tóm tắt với trọng tâm cụ thể |
| `/init` | Tạo file CLAUDE.md cho project |
| `/model` | Chuyển đổi model (Opus/Sonnet/Haiku) |
| `/effort` | Điều chỉnh mức effort (low/medium/high) |
| `/login` | Đăng nhập lại |
| `/permissions` | Quản lý quyền cho commands |
| `/sandbox` | Bật/tắt sandbox mode |
| `/hooks` | Cấu hình hooks |
| `/agents` | Xem/tạo subagents |
| `/resume` | Resume session cũ |
| `/rename` | Đặt tên session |
| `/rewind` | Quay lại checkpoint trước |
| `/commit-push-pr` | Commit + Push + Tạo PR |
| `/config` | Cấu hình settings |

### 🔧 Phím tắt quan trọng

| Phím | Công dụng |
|------|-----------|
| `Esc` | Dừng Claude giữa chừng (giữ context) |
| `Esc` + `Esc` | Mở rewind menu |
| `Shift + Tab` | Chuyển mode: Normal → Auto-Accept → Plan |
| `Ctrl + O` | Toggle verbose mode (xem thinking) |
| `Option + T` (macOS) | Toggle extended thinking on/off |
| `Ctrl + G` | Mở plan trong text editor |
| `Ctrl + C` | Thoát Claude Code |

---

## 3. BẮT ĐẦU SỬ DỤNG - TỪNG BƯỚC

### 📖 Bước 1: Mở project

```bash
# Vào thư mục project
cd /Users/vudangkhoa/Working/ClaudeCode

# Khởi động Claude Code
claude
```

### 📖 Bước 2: Hỏi Claude về project

```
> give me an overview of this codebase

> what technologies does this project use?

> explain the folder structure

> where is the main entry point?
```

### 📖 Bước 3: Yêu cầu thực hiện task đầu tiên

```
> add a hello world function to the main file
```

**Claude sẽ:**
1. ✅ Tìm file phù hợp
2. ✅ Hiển thị code thay đổi (diff)
3. ✅ Hỏi bạn xác nhận
4. ✅ Thực hiện chỉnh sửa

### 📖 Bước 4: Sử dụng Git

```
> what files have I changed?

> commit my changes with a descriptive message

> create a new branch called feature/my-feature

> show me the last 5 commits
```

### 📖 Bước 5: Debug & Fix bugs

```
> I'm seeing an error when I run npm test

> there's a bug where users can submit empty forms - fix it

> review my changes and suggest improvements
```

---

## 4. THIẾT LẬP DỰ ÁN VỚI CLAUDE.md

### 🎯 Tại sao cần CLAUDE.md?

`CLAUDE.md` là file đặc biệt mà Claude đọc **đầu tiên** khi bắt đầu mọi conversation. Đây là cách "dạy" Claude về project của bạn.

### 🎯 Tạo CLAUDE.md tự động

```bash
# Trong Claude Code session:
/init
```

Lệnh `/init` phân tích codebase và tạo CLAUDE.md phù hợp.

### 🎯 Cấu trúc CLAUDE.md mẫu

```markdown
# Code Style
- Use ES modules (import/export), NOT CommonJS (require)
- Destructure imports when possible (e.g., import { foo } from 'bar')
- Use TypeScript strict mode
- Prefer functional components in React

# Workflow
- ALWAYS run typecheck after making code changes: npm run typecheck
- Prefer running single tests, not the whole test suite
- Test command: npm test -- --testPathPattern=<test-file>
- Lint command: npm run lint

# Architecture
- Backend: Express.js + PostgreSQL
- Frontend: React + TypeScript + Tailwind CSS
- API follows RESTful conventions
- All API responses use standard format: { data, error, message }

# Git Conventions
- Branch naming: feature/xxx, bugfix/xxx, hotfix/xxx
- Commit messages: conventional commits (feat:, fix:, docs:, refactor:)
- Always create PR for review, never push directly to main

# IMPORTANT
- NEVER modify migration files that have been deployed
- ALWAYS add error handling for async operations
- Database queries MUST use parameterized statements (no string concatenation)
```

### 🎯 Vị trí đặt CLAUDE.md

| Vị trí | Phạm vi |
|--------|---------|
| `~/.claude/CLAUDE.md` | Áp dụng cho TẤT CẢ sessions |
| `./CLAUDE.md` (project root) | Áp dụng cho project này, share với team qua git |
| `./CLAUDE.local.md` | Cá nhân, thêm vào .gitignore |
| `./subfolder/CLAUDE.md` | Áp dụng khi làm việc trong subfolder đó |

### 🎯 Import files khác trong CLAUDE.md

```markdown
See @README.md for project overview and @package.json for npm commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
- Personal overrides: @~/.claude/my-project-instructions.md
```

### ⚠️ Lưu ý quan trọng

- Giữ CLAUDE.md **ngắn gọn** - quá dài Claude sẽ bỏ qua
- Chỉ viết những gì Claude **không thể tự suy luận**
- Dùng "IMPORTANT" hoặc "YOU MUST" cho rules quan trọng
- Review thường xuyên, cắt bỏ rules không cần thiết
- Check CLAUDE.md vào git để team cùng dùng

---

## 5. WORKFLOWS HÀNG NGÀY

### 🔄 Workflow 1: Khám phá codebase mới

```
> give me an overview of this codebase

> explain the main architecture patterns used here

> what are the key data models?

> how is authentication handled?

> trace the login process from front-end to database
```

### 🔄 Workflow 2: Fix bug

```
# Bước 1: Mô tả lỗi
> I'm seeing this error when running npm test: [paste error]

# Bước 2: Claude phân tích & đề xuất
> suggest a few ways to fix the @ts-ignore in user.ts

# Bước 3: Áp dụng sửa lỗi
> update user.ts to add the null check you suggested

# Bước 4: Verify
> run the tests to make sure the fix works
```

### 🔄 Workflow 3: Phát triển feature mới

```
# Bước 1: Planning (Plan Mode - Shift+Tab x2)
> I need to add Google OAuth. What files need to change?
> What's the session flow? Create a plan.

# Bước 2: Review plan (Ctrl+G để mở editor)

# Bước 3: Implementation (Normal Mode - Shift+Tab)
> implement the OAuth flow from your plan.
> write tests for the callback handler,
> run the test suite and fix any failures.

# Bước 4: Commit & PR
> commit with a descriptive message and open a PR
```

### 🔄 Workflow 4: Viết tests

```
> find functions in UserService.ts that are not covered by tests

> add tests for the user service covering edge cases

> run the new tests and fix any failures
```

### 🔄 Workflow 5: Refactor code

```
> find deprecated API usage in our codebase

> suggest how to refactor utils.js to use modern JavaScript features

> refactor utils.js to use ES2024 features while maintaining the same behavior

> run tests for the refactored code
```

### 🔄 Workflow 6: Code review

```
> review my recent code changes for security issues

> review the changes in this PR and suggest improvements

> check the auth module for potential vulnerabilities
```

### 🔄 Workflow 7: Documentation

```
> find functions without proper JSDoc comments in the auth module

> add JSDoc comments to the undocumented functions in auth.js

> update the README with installation instructions
```

### 🔄 Workflow 8: Git operations

```
> what files have I changed?

> commit my changes with a descriptive message

> help me resolve merge conflicts

> create a new branch called feature/user-auth

> /commit-push-pr   ← Skill tự động: commit + push + tạo PR
```

---

## 6. PLAN MODE - LÊN KẾ HOẠCH AN TOÀN

### 🧭 Plan Mode là gì?

Plan Mode cho phép Claude **chỉ đọc** codebase mà **không sửa đổi** gì. Hoàn hảo để:
- Khám phá codebase trước khi thay đổi
- Lập kế hoạch cho thay đổi phức tạp
- Review code an toàn

### 🧭 Cách bật Plan Mode

**Cách 1: Phím tắt trong session**
```
Shift + Tab → Auto-Accept Mode (⏵⏵ accept edits on)
Shift + Tab → Plan Mode (⏸ plan mode on)
Shift + Tab → Normal Mode
```

**Cách 2: Khởi động trực tiếp**
```bash
claude --permission-mode plan
```

**Cách 3: Headless mode**
```bash
claude --permission-mode plan -p "Analyze the authentication system and suggest improvements"
```

**Cách 4: Set làm mặc định**
```json
// .claude/settings.json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

### 🧭 Quy trình 4 bước chuẩn

```
📖 EXPLORE (Plan Mode)
> read /src/auth and understand how we handle sessions and login.
> also look at how we manage environment variables for secrets.

📋 PLAN (Plan Mode)
> I want to add Google OAuth. What files need to change?
> What's the session flow? Create a plan.
> (Ctrl+G để mở plan trong editor, chỉnh sửa trực tiếp)

🔨 IMPLEMENT (Normal Mode - Shift+Tab)
> implement the OAuth flow from your plan.
> write tests for the callback handler,
> run the test suite and fix any failures.

✅ COMMIT (Normal Mode)
> commit with a descriptive message and open a PR
```

### ⚠️ Khi nào KHÔNG cần Plan Mode

Bỏ qua plan khi task **đơn giản** - sửa typo, thêm log, đổi tên biến. Plan Mode thêm overhead không cần thiết cho các task nhỏ.

---

## 7. KỸ THUẬT PROMPT HIỆU QUẢ

### ✍️ Nguyên tắc vàng: Cung cấp cách VERIFY

> **Đây là điều QUAN TRỌNG NHẤT** để Claude làm việc tốt!

| ❌ Không tốt | ✅ Tốt |
|-------------|--------|
| "implement a function that validates email addresses" | "write a validateEmail function. test cases: user@example.com → true, invalid → false, user@.com → false. **run the tests after implementing**" |
| "make the dashboard look better" | "[paste screenshot] implement this design. **take a screenshot of the result and compare**" |
| "the build is failing" | "the build fails with this error: [paste error]. fix it and **verify the build succeeds**. address root cause" |

### ✍️ Hãy cụ thể

| ❌ Mơ hồ | ✅ Cụ thể |
|----------|----------|
| "add tests for foo.py" | "write a test for foo.py covering the edge case where the user is logged out. avoid mocks." |
| "fix the login bug" | "users report login fails after session timeout. check auth flow in src/auth/, especially token refresh. write a failing test, then fix it" |
| "add a calendar widget" | "look at how existing widgets are implemented on the home page. HotDogWidget.php is a good example. follow the pattern to implement a new calendar widget" |

### ✍️ Reference files với @

```
> Explain the logic in @src/utils/auth.js

> What's the structure of @src/components?

> Compare @src/old/handler.js and @src/new/handler.js
```

### ✍️ Paste ảnh trực tiếp

- **Kéo thả** ảnh vào Claude Code window
- **Ctrl+V** để paste ảnh từ clipboard (KHÔNG dùng Cmd+V)
- Đặc biệt hữu ích cho UI bugs, mockups, error screenshots

### ✍️ Pipe data vào Claude

```bash
# Gửi nội dung file
cat error.log | claude -p "explain the root cause of this build error"

# Gửi output của lệnh
npm test 2>&1 | claude -p "fix these test failures"

# Gửi diff
git diff | claude -p "review these changes"
```

### ✍️ Để Claude phỏng vấn bạn (cho features lớn)

```
I want to build [brief description]. Interview me in detail using the AskUserQuestion tool.

Ask about technical implementation, UI/UX, edge cases, concerns, and tradeoffs.
Don't ask obvious questions, dig into the hard parts I might not have considered.

Keep interviewing until we've covered everything, then write a complete spec to SPEC.md.
```

→ Sau đó: Mở session MỚI để implement từ SPEC.md (context sạch!)

---

## 8. QUẢN LÝ SESSIONS

### 📂 Sessions là gì?

Mỗi conversation với Claude là một **session**. Sessions được lưu tự động và có thể resume.

### 📂 Tiếp tục session gần nhất

```bash
# Từ terminal
claude --continue    # hoặc claude -c

# Từ trong session
/resume
```

### 📂 Đặt tên session

```
/rename auth-refactor
/rename debugging-memory-leak
/rename feature-oauth
```

### 📂 Resume session cụ thể

```bash
# Từ terminal
claude --resume auth-refactor

# Từ trong session
/resume auth-refactor
```

### 📂 Session picker

Chạy `/resume` hoặc `claude --resume` (không có tên) để mở **picker**:

| Phím | Chức năng |
|------|-----------|
| `↑/↓` | Di chuyển giữa sessions |
| `→/←` | Mở/đóng nhóm sessions |
| `Enter` | Chọn session |
| `P` | Preview session |
| `R` | Đổi tên session |
| `/` | Tìm kiếm |
| `A` | Toggle tất cả projects |
| `B` | Lọc theo git branch |
| `Esc` | Thoát |

### 📂 Quản lý context (CỰC KỲ QUAN TRỌNG!)

> ⚠️ **Nguyên tắc #1:** Context window ĐẦY = Claude hoạt động KÉM.

```
# XÓA context giữa các task không liên quan
/clear

# Tóm tắt context khi dài quá
/compact

# Tóm tắt với trọng tâm
/compact Focus on the API changes we discussed

# Rewind về checkpoint trước
Esc + Esc → chọn checkpoint → Summarize from here
```

**Dấu hiệu cần /clear:**
- Claude bắt đầu "quên" instructions
- Claude lặp lại sai lầm đã sửa
- Bạn chuyển sang task hoàn toàn khác
- Đã sửa Claude 2 lần mà vẫn sai → `/clear` + viết prompt tốt hơn

### 📂 Checkpoints & Rewind

Mỗi action Claude tạo **checkpoint** tự động:

```
# Mở rewind menu
Esc + Esc   hoặc   /rewind

# Tùy chọn:
- Restore conversation only
- Restore code only  
- Restore both
- Summarize from selected message
```

→ Cho phép bạn **thử liều** rồi rewind nếu không ổn!

---

## 9. SUBAGENTS & AGENT TEAMS

### 🤖 Subagents - Phân quyền nhiệm vụ

Subagents chạy trong **context riêng**, không làm đầy context chính.

**Dùng subagents để research:**
```
> Use subagents to investigate how our authentication system handles token
> refresh, and whether we have any existing OAuth utilities I should reuse.
```

**Dùng subagents để verify:**
```
> use a subagent to review this code for edge cases
```

### 🤖 Tạo custom subagents

Tạo file trong `.claude/agents/`:

```markdown
<!-- .claude/agents/security-reviewer.md -->
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling

Provide specific line references and suggested fixes.
```

**Sử dụng:**
```
> Use the security-reviewer subagent to check the auth module

> /agents   ← Xem tất cả subagents
```

### 🤖 Agent Teams (Research Preview) - TÍNH NĂNG MỚI!

Tạo team gồm nhiều agents làm việc **song song & phối hợp**:

```
# Khởi tạo
> Tạo một agent team:
> - Agent 1 (Opus): Kiến trúc API backend
> - Agent 2 (Sonnet): Xây dựng frontend components
> - Agent 3 (Opus): Review bảo mật

# Agents tự động:
# 1. Tạo task queue chung
# 2. Nhận tasks từ queue
# 3. Nhắn tin với nhau
# 4. Phối hợp unblock lẫn nhau
```

**Điều khiển agent teams:**
- `Shift + Up/Down`: Chuyển đổi giữa agents
- Chat trực tiếp với từng agent
- Sử dụng **tmux** để quản lý

**Agent teams tốt nhất cho:**
- Tasks chia được thành nhiều phần độc lập
- Codebase reviews lớn
- Phát triển song song nhiều components

---

## 10. SKILLS - TẠO KỸ NĂNG RIÊNG

### 🎯 Skills là gì?

Skills là kiến thức chuyên biệt mà Claude load **khi cần**, không gây bloat context.

### 🎯 Tạo skill đơn giản

```markdown
<!-- .claude/skills/api-conventions/SKILL.md -->
---
name: api-conventions
description: REST API design conventions for our services
---
# API Conventions
- Use kebab-case for URL paths
- Use camelCase for JSON properties
- Always include pagination for list endpoints
- Version APIs in the URL path (/v1/, /v2/)
```

### 🎯 Tạo skill workflow (có thể invoke)

```markdown
<!-- .claude/skills/fix-issue/SKILL.md -->
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---
Analyze and fix the GitHub issue: $ARGUMENTS.

1. Use `gh issue view` to get the issue details
2. Understand the problem described in the issue
3. Search the codebase for relevant files
4. Implement the necessary changes to fix the issue
5. Write and run tests to verify the fix
6. Ensure code passes linting and type checking
7. Create a descriptive commit message
8. Push and create a PR
```

**Sử dụng:**
```
/fix-issue 1234
```

### 🎯 Skill vs CLAUDE.md

| CLAUDE.md | Skills |
|-----------|--------|
| Load MỌI session | Load KHI CẦN |
| Rules chung cho project | Kiến thức chuyên biệt |
| Ngắn gọn, tổng quát | Chi tiết, domain-specific |

---

## 11. MCP - KẾT NỐI CÔNG CỤ BÊN NGOÀI

### 🔗 MCP (Model Context Protocol) là gì?

MCP cho phép Claude kết nối với các dịch vụ bên ngoài: Notion, Figma, Jira, database, Google Drive, Slack...

### 🔗 Thêm MCP server

```bash
claude mcp add <server-name> <command>
```

**Ví dụ kết nối GitHub:**
```bash
# Cài gh CLI trước (nếu chưa có)
brew install gh
gh auth login

# Claude tự động sử dụng gh CLI
> create a PR for my changes
> list open issues on this repo
```

**Ví dụ kết nối custom MCP:**
```bash
# Kết nối Figma
claude mcp add figma npx @anthropic/mcp-figma

# Kết nối Slack
claude mcp add slack npx @anthropic/mcp-slack
```

**Reference MCP resources:**
```
> Show me the data from @github:repos/owner/repo/issues
```

---

## 12. HOOKS - TỰ ĐỘNG HÓA

### ⚡ Hooks là gì?

Hooks là scripts chạy **tự động** tại các điểm cụ thể trong workflow của Claude. Khác với CLAUDE.md (advisory), hooks **đảm bảo** action xảy ra.

### ⚡ Tạo hooks

**Cách 1: Nhờ Claude viết**
```
> Write a hook that runs eslint after every file edit

> Write a hook that blocks writes to the migrations folder
```

**Cách 2: Interactive**
```
/hooks
```

**Cách 3: File cấu hình**
Sửa `.claude/settings.json` trực tiếp.

### ⚡ Ví dụ hooks hữu ích

```
# Auto lint sau khi sửa file
> Write a hook that runs "npm run lint -- --fix" after every file edit

# Block sửa file production config
> Write a hook that prevents editing any file in /config/production/

# Auto format code
> Write a hook that runs prettier on any .ts file after editing
```

---

## 13. TÍCH HỢP IDE (VS Code & JetBrains)

### 💻 VS Code Extension

**Cài đặt:**
1. Mở VS Code
2. Extensions (Cmd+Shift+X)
3. Search "Claude Code"
4. Install

**Tính năng:**
- Inline diffs trực tiếp trong editor
- @-mentions để reference files
- Plan review
- Integration với terminal

### 💻 JetBrains Plugin

**Hỗ trợ:** IntelliJ IDEA, PyCharm, WebStorm, etc.

**Cài đặt:**
1. Settings → Plugins
2. Search "Claude Code"
3. Install & restart

**Tính năng:**
- IDE diff viewing
- Context sharing
- Integrated terminal

### 💻 Chrome Extension (Beta)

Kết nối Claude Code với browser cho:
- Live debugging
- Design verification
- Web app testing
- UI comparison

### 💻 Desktop App

Ứng dụng standalone với:
- Diff review
- Parallel sessions via git worktrees
- Launch cloud sessions

---

## 14. HEADLESS MODE & CI/CD

### 🔧 Headless Mode

Chạy Claude **không cần interactive session**, hoàn hảo cho automation:

```bash
# Query đơn giản
claude -p "Explain what this project does"

# Output JSON cho scripts
claude -p "List all API endpoints" --output-format json

# Streaming real-time
claude -p "Analyze this log file" --output-format stream-json

# Pipe data
cat build-error.txt | claude -p "explain the root cause" > output.txt
```

### 🔧 Tích hợp CI/CD

**GitHub Actions:**
```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review
on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Claude Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "Review the changes in this PR for bugs, security issues, and code quality"
```

**Trong package.json:**
```json
{
  "scripts": {
    "lint:claude": "claude -p 'you are a linter. look at changes vs. main and report issues related to typos. filename:line on one line, description on second.'",
    "review": "claude -p 'review all changed files and suggest improvements'"
  }
}
```

### 🔧 Fan Out - Xử lý hàng loạt

```bash
# Bước 1: Claude liệt kê files cần migrate
claude -p "list all Python files that need migrating" > files.txt

# Bước 2: Loop xử lý từng file
for file in $(cat files.txt); do
  claude -p "Migrate $file from React to Vue. Return OK or FAIL." \
    --allowedTools "Edit,Bash(git commit *)"
done
```

### 🔧 Safe Autonomous Mode

```bash
# Bypass tất cả permission checks (CẨN THẬN!)
claude --dangerously-skip-permissions

# ⚠️ CHỈ SỬ DỤNG trong sandbox không có internet
# Rủi ro: data loss, system corruption, data exfiltration
```

**An toàn hơn:** Dùng `/sandbox` thay vì skip permissions.

---

## 15. MẸO TỐI ƯU CHI PHÍ & HIỆU SUẤT

### 💡 Tiết kiệm tokens (= tiết kiệm tiền)

1. **`/clear` thường xuyên** giữa các task không liên quan
2. **`/compact`** khi context dài
3. **`/effort low`** cho task đơn giản (tiết kiệm thinking tokens)
4. **Dùng Sonnet** cho task đơn giản (`/model` để chuyển)
5. **Subagents** cho research (không làm đầy main context)
6. **Scope hẹp** - nói rõ file nào, function nào

### 💡 Tăng tốc

1. **Cụ thể từ đầu** - prompt tốt = ít sửa = ít tốn tokens
2. **Cung cấp cách verify** - Claude tự check, ít fail
3. **@file** thay vì mô tả - Claude đọc trực tiếp
4. **Plan trước** cho task phức tạp
5. **Permission allowlists** - `/permissions` để bớt hỏi permission

### 💡 Chọn effort level phù hợp

```
/effort low     ← Task đơn giản: sửa typo, đổi tên, thêm log
/effort medium  ← Task trung bình: implement function, fix bug rõ ràng
/effort high    ← Mặc định. Task phức tạp: architecture, debug khó
```

### 💡 Chọn model phù hợp

```
/model
```

| Model | Dùng cho | Cost |
|-------|----------|------|
| **Opus 4.6** | Architecture, complex debug, security review | $$$ |
| **Sonnet 4.5** | Daily coding, simple features, tests | $$ |
| **Haiku** | Quick questions, simple edits | $ |

---

## 16. LỖI THƯỜNG GẶP & CÁCH KHẮC PHỤC

### ❌ "Kitchen Sink Session"

**Vấn đề:** Hỏi nhiều task không liên quan trong 1 session → context đầy rác

**Fix:** `/clear` giữa các task không liên quan

### ❌ Sửa đi sửa lại không ổn

**Vấn đề:** Sửa Claude > 2 lần mà vẫn sai

**Fix:** `/clear` → Viết prompt mới tốt hơn với kiến thức đã học

### ❌ CLAUDE.md quá dài

**Vấn đề:** Claude bỏ qua rules vì file quá nhiều

**Fix:** Cắt bỏ những gì Claude đã biết. Chuyển domain knowledge sang Skills.

### ❌ Claude explore quá nhiều

**Vấn đề:** Hỏi "investigate" mà không scope → đọc hàng trăm files

**Fix:** Scope hẹp hơn hoặc dùng subagent để explore riêng

### ❌ Code looks right but doesn't work

**Vấn đề:** Không cung cấp cách verify

**Fix:** LUÔN cho Claude cách test: unit tests, lint commands, expected outputs

### ❌ Permission prompts liên tục

**Fix:**
```
/permissions
# Thêm commands thường dùng vào allowlist:
# npm run lint, npm test, git commit, etc.
```

---

## 17. CHECKLIST SETUP CHO TEAM MỚI

### ✅ Mỗi thành viên team cần làm:

```
□ Cài đặt Claude Code:
  curl -fsSL https://claude.ai/install.sh | bash

□ Đăng nhập:
  claude → Login với tài khoản Pro/Team

□ Kiểm tra version:
  claude --version

□ Cài VS Code extension:
  Extensions → Search "Claude Code" → Install

□ Cài gh CLI (cho GitHub integration):
  brew install gh && gh auth login

□ Tạo personal CLAUDE.md:
  ~/.claude/CLAUDE.md (preferences cá nhân)

□ Test thử:
  cd <project> && claude
  > give me an overview of this codebase
```

### ✅ Team Lead cần làm:

```
□ Tạo project CLAUDE.md:
  /init → chỉnh sửa → git commit

□ Tạo Skills cho team:
  .claude/skills/ (conventions, workflows)

□ Tạo custom Subagents:
  .claude/agents/ (reviewer, tester, etc.)

□ Setup Hooks:
  /hooks (lint, format, test)

□ Setup MCP connections:
  claude mcp add (Jira, Slack, etc.)

□ Setup permissions:
  .claude/settings.json

□ Document workflows:
  How team uses Claude Code (this doc!)
```

### ✅ Cấu trúc thư mục .claude đầy đủ:

```
project/
├── CLAUDE.md                    ← Rules chung (git tracked)
├── CLAUDE.local.md              ← Rules cá nhân (.gitignore)
├── .claude/
│   ├── settings.json            ← Permissions, hooks config
│   ├── skills/
│   │   ├── api-conventions/
│   │   │   └── SKILL.md
│   │   ├── fix-issue/
│   │   │   └── SKILL.md
│   │   └── deploy/
│   │       └── SKILL.md
│   └── agents/
│       ├── security-reviewer.md
│       ├── code-reviewer.md
│       └── test-writer.md
└── ...
```

---

## 📚 QUICK REFERENCE CARD

```
╔══════════════════════════════════════════════════════╗
║              CLAUDE CODE QUICK REFERENCE              ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  KHỞI ĐỘNG                                          ║
║  claude              → Interactive mode               ║
║  claude -c           → Continue last session          ║
║  claude -r           → Resume session picker          ║
║  claude -p "..."     → Headless mode                  ║
║                                                      ║
║  TRONG SESSION                                       ║
║  /clear              → Xóa context (dùng thường!)    ║
║  /compact            → Tóm tắt context               ║
║  /init               → Tạo CLAUDE.md                  ║
║  /model              → Đổi model                      ║
║  /effort             → Đổi effort level               ║
║  /help               → Xem commands                   ║
║  /resume             → Resume session                 ║
║  /rename             → Đặt tên session                ║
║  /rewind             → Quay lại checkpoint            ║
║  /commit-push-pr     → Commit + Push + PR             ║
║  /agents             → Xem subagents                  ║
║  /hooks              → Cấu hình hooks                 ║
║  /permissions        → Quản lý quyền                  ║
║  /sandbox            → Bật sandbox                    ║
║                                                      ║
║  PHÍM TẮT                                           ║
║  Esc                 → Dừng Claude                    ║
║  Esc + Esc           → Rewind menu                    ║
║  Shift + Tab         → Đổi mode (Normal/Auto/Plan)    ║
║  Ctrl + O            → Toggle verbose                 ║
║  Option + T          → Toggle thinking                ║
║  Ctrl + G            → Mở plan trong editor           ║
║  @filename           → Reference file                 ║
║  Ctrl + V            → Paste image                    ║
║                                                      ║
║  EFFORT LEVELS                                       ║
║  low    → Nhanh, rẻ (task đơn giản)                  ║
║  medium → Cân bằng                                    ║
║  high   → Mặc định (task phức tạp)                   ║
║                                                      ║
║  NGUYÊN TẮC VÀNG                                    ║
║  1. /clear giữa các task không liên quan             ║
║  2. Luôn cho Claude cách VERIFY                      ║
║  3. Cụ thể > mơ hồ                                  ║
║  4. Sửa 2 lần không ổn → /clear + prompt mới        ║
║  5. Dùng subagents cho research                      ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

---

## 🔗 TÀI LIỆU THAM KHẢO

| Tài liệu | Link |
|-----------|------|
| Tổng quan | https://code.claude.com/docs/en/overview |
| Quickstart | https://code.claude.com/docs/en/quickstart |
| Common Workflows | https://code.claude.com/docs/en/common-workflows |
| Best Practices | https://code.claude.com/docs/en/best-practices |
| Agent Teams | https://code.claude.com/docs/en/agent-teams |
| Skills | https://code.claude.com/docs/en/skills |
| Subagents | https://code.claude.com/docs/en/sub-agents |
| MCP | https://code.claude.com/docs/en/mcp |
| Hooks | https://code.claude.com/docs/en/hooks-guide |
| Settings | https://code.claude.com/docs/en/settings |
| CLI Reference | https://code.claude.com/docs/en/cli-reference |
| VS Code | https://code.claude.com/docs/en/vs-code |
| JetBrains | https://code.claude.com/docs/en/jetbrains |
| Desktop App | https://code.claude.com/docs/en/desktop |
| GitHub Actions | https://code.claude.com/docs/en/github-actions |
| Pricing | https://claude.com/pricing |
| Support | https://support.claude.com/ |
| Discord | https://www.anthropic.com/discord |

---

*Tài liệu tạo: 8/2/2026 | Claude Code v2.1.37 | macOS*

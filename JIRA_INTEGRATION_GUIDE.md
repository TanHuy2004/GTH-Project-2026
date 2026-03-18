# JIRA INTEGRATION GUIDE - GREEN TECH HUB

## 🔗 Kết nối Jira với Git

### Cấu hình đã tạo:

```
GREEN-TECH-HUB/
├── .jira/
│   └── config.json          # Jira project configuration
├── .vscode/
│   ├── settings.json        # VSCode Jira integration
│   └── tasks.json           # Git & Jira tasks
├── JIRA_PROJECT_SETUP.md    # Project documentation
└── SCRUM_BOARD.md           # Sprint board
```

---

## 📝 Hướng dẫn sử dụng Atlassian Extension

### Bước 1: Kết nối Jira Account

1. Mở VS Code
2. Nhấn `Ctrl+Shift+P` (Windows) hoặc `Cmd+Shift+P` (Mac)
3. Gõ: `Atlassian: Sign in to Jira`
4. Chọn login method:
   - **Atlassian Account**: Login với email/password
   - **API Token**: Tạo token tại [atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)

### Bước 2: Cấu hình Workspace

1. Nhấn `Ctrl+Shift+P`
2. Gõ: `Atlassian: Select a site`
3. Nhập Jira URL của bạn
4. Chọn project: `GTH - Green Tech Hub`

---

## 🚀 Workflow với Jira

### Tạo Issue mới trong Jira:

```bash
# Trong VS Code: Ctrl+Shift+P
> Atlassian: Create Issue

# Hoặc qua browser:
https://your-domain.atlassian.net/browse/GTH
```

### Bắt đầu làm việc với Issue:

```bash
# 1. Tạo feature branch
git checkout -b feature/GTH-17-description

# 2. Trong VS Code: Ctrl+Shift+P
> Atlassian: Transition issue
> Select: GTH-17
> Transition to: In Progress
```

### Commit code với Jira ID:

```bash
# Quy tắc commit message:
git commit -m "GTH-17: Add Google Analytics tracking"

# VS Code Task:
Ctrl+Shift+P > Tasks: Run Task > Jira: Commit with Issue ID
```

### Tạo Pull Request:

```bash
# Push branch
git push -u origin feature/GTH-17-add-analytics

# Tạo PR (trong VS Code):
Ctrl+Shift+P > Atlassian: Create Pull Request
```

---

## 📊 Theo dõi Progress

### Scrum Board trong VS Code:

```bash
# View Sprint Board
Ctrl+Shift+P > Atlassian: View Board
```

### Check Issue Status:

```bash
# View issue details
Ctrl+Shift+P > Atlassian: Show Issue
> Enter: GTH-17
```

---

## 🔗 Git Branch ↔ Jira Issue Mapping

| Jira Issue | Feature Branch | Commit Message |
|------------|----------------|----------------|
| GTH-1 | `feature/GTH-1-init-repo` | `GTH-1: Initialize repository` |
| GTH-4 | `feature/GTH-4-hero-section` | `GTH-4: Build hero section` |
| GTH-5 | `feature/GTH-5-contact-form` | `GTH-5: Add contact form` |
| GTH-12 | `bugfix/GTH-12-utf8-fix` | `GTH-12: Fix Vietnamese encoding` |

---

## 🎯 Transition Workflow

```
┌─────────┐    ┌──────────────┐    ┌─────────────┐
│   TO DO  │ -> │ IN PROGRESS  │ -> │ CODE REVIEW │
└─────────┘    └──────────────┘    └─────────────┘
     ↑                                    │
     │                                    v
┌─────────┐                          ┌─────────┐
│  DONE   │ <- ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  │ TESTING │
└─────────┘                          └─────────┘
```

### Commands:

```bash
# Transition issue via CLI
jira issue transition GTH-17 "In Progress"

# Or in VS Code
Ctrl+Shift+P > Atlassian: Transition issue > Select state
```

---

## 🐛 Bug Reporting Flow

```bash
# 1. Tạo Bug trong Jira
Ctrl+Shift+P > Atlassian: Create Issue
> Type: Bug
> Priority: High
> Summary: Form không nhận ký tự tiếng Việt

# 2. Link to related Story
> Linked Issues: Relates to GTH-05

# 3. Tạo bugfix branch
git checkout -b bugfix/GTH-12-utf8-fix

# 4. Fix and commit
git commit -m "GTH-12: Fix Vietnamese character encoding"

# 5. Transition issue
> GTH-12: In Progress → Code Review → Testing → Done
```

---

## 📈 Sprint Tracking

### Burndown Chart:

```
Sprint 1 - 120 minutes target

Story Points: 19
Completed:    19 (100%)
Velocity:     19 SP/sprint

Day     ─ Ideal    ─ Actual
1       | 19        19
2       | 12        8
3       | 6         0 ✅
```

### Velocity Tracking:

| Sprint | Planned | Completed | Status |
|--------|---------|-----------|--------|
| Sprint 1 | 19 SP | 19 SP | ✅ Done |
| Sprint 2 | TBD | TBD | Planning |

---

## 🔧 Quick Commands Reference

```bash
# === GIT COMMANDS ===
git status                                    # Check status
git checkout -b feature/GTH-XX-desc            # Create feature branch
git commit -m "GTH-XX: message"                # Commit with issue ID
git push -u origin feature/GTH-XX-desc         # Push to remote

# === JIRA COMMANDS (via Atlassian CLI) ===
jira issue list                                # List all issues
jira issue show GTH-XX                         # Show issue details
jira issue transition GTH-XX "In Progress"     # Change status
jira sprint list                               # List sprints
jira board show                                # Show board

# === VS CODE SHORTCUTS ===
Ctrl+Shift+P > Atlassian: Create Issue         # New issue
Ctrl+Shift+P > Atlassian: Show Issue          # View issue
Ctrl+Shift+P > Atlassian: Transition issue    # Change status
Ctrl+Shift+P > Tasks: Run Task                # Run Git tasks
```

---

## ✅ Testing Checklist

Để đóng issue, đảm bảo:

- [ ] Code đã được commit với đúng Jira ID
- [ ] Pull Request đã được tạo và reviewed
- [ ] Tests passed (manual/automated)
- [ ] Issue transitioned to "Done"
- [ ] Documentation updated (nếu cần)

---

## 📞 Support

- **Jira Project**: [GTH - Green Tech Hub](https://your-domain.atlassian.net/projects/GTH)
- **GitHub Repo**: [GTH-Project-2026](https://github.com/TanHuy2004/GTH-Project-2026)
- **Atlassian Docs**: [atlassian.com](https://developer.atlassian.com/)

# 🌿 Green Tech Hub

> **Technology for a Greener Future** - Nền tảng kết nối các giải pháp công nghệ bảo vệ môi trường

[![Jira](https://img.shields.io/badge/Jira-GTH-blue)](https://your-domain.atlassian.net/projects/GTH)
[![GitHub](https://img.shields.io/badge/GitHub-GTH--Project--2026-green)](https://github.com/TanHuy2004/GTH-Project-2026)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📋 Project Overview

**Project Name**: Green Tech Hub (GTH)
**Project Type**: Scrum Software Project
**Project Key**: GTH
**Sprint Duration**: 120 minutes

### Mục tiêu
Xây dựng Landing Page giới thiệu dự án để kêu gọi đối tác, với các giải pháp công nghệ xanh:
- ☀️ **Solar Energy** - Năng lượng mặt trời
- ♻️ **Waste Management** - Quản lý rác thải
- 💧 **Smart Irrigation** - Tưới tiêu thông minh

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/TanHuy2004/GTH-Project-2026.git
cd GREEN-TECH-HUB

# Open in browser
open index.html
```

---

## 📁 Project Structure

```
GREEN-TECH-HUB/
├── index.html                    # Landing page chính
├── style.css                     # Responsive CSS với Media Queries
├── .gitignore                    # Git ignore rules
├── .jira/
│   └── config.json               # Jira project configuration
├── .vscode/
│   ├── settings.json             # VSCode + Jira settings
│   └── tasks.json                # Git & Jira tasks
├── JIRA_INTEGRATION_GUIDE.md     # Hướng dẫn kết nối Jira
├── JIRA_PROJECT_SETUP.md         # Project documentation
├── SCRUM_BOARD.md                # Sprint board
└── README.md                     # This file
```

---

## 🔗 Jira Integration

### Cấu hình Atlassian Extension

1. **Sign in to Jira**:
   ```
   Ctrl+Shift+P > Atlassian: Sign in to Jira
   ```

2. **Select Workspace**:
   ```
   URL: https://your-domain.atlassian.net
   Project: GTH - Green Tech Hub
   ```

3. **Xem chi tiết**: [JIRA_INTEGRATION_GUIDE.md](JIRA_INTEGRATION_GUIDE.md)

---

## 📊 Project Management

### EPICs

| Epic ID | Name | Description |
|---------|------|-------------|
| GTH-EPIC-1 | Foundation & Infrastructure | Thiết lập môi trường phát triển |
| GTH-EPIC-2 | Web Interface (Frontend) | Xây dựng Landing Page |
| GTH-EPIC-3 | Source Control Management | Quản lý phiên bản Git |
| GTH-EPIC-4 | Quality Assurance | Kiểm thử và quản lý lỗi |

### Workflow

```
TO DO → IN PROGRESS → CODE REVIEW → TESTING → DONE
```

### Issues Status

| ID | Type | Summary | Status |
|----|------|---------|--------|
| GTH-1 | Task | Initialize Git repository | ✅ Done |
| GTH-4 | Story | View green technology solutions | ✅ Done |
| GTH-5 | Story | Submit contact information | ✅ Done |
| GTH-6 | Story | Responsive design on mobile | ✅ Done |
| GTH-12 | Bug | Vietnamese character encoding | ✅ Fixed |
| GTH-13 | Task | Jira integration setup | ✅ Done |
| GTH-14 | Task | Cross-browser testing | 📋 To Do |

---

## 🛠️ Development Workflow

### Git Branch Naming

```bash
feature/{issueId}-{description}
# Example: feature/GTH-5-contact-form
```

### Commit Message Pattern

```bash
{issueId}: {message}
# Example: GTH-5: Add contact form with validation
```

### Create Feature Branch

```bash
# 1. Transition issue to "In Progress"
# In VS Code: Ctrl+Shift+P > Atlassian: Transition issue

# 2. Create branch
git checkout -b feature/GTH-XX-description

# 3. Make changes and commit
git add .
git commit -m "GTH-XX: Description"

# 4. Push and create PR
git push -u origin feature/GTH-XX-description
```

---

## 📱 Landing Page Features

### Sections

| Section | Description |
|---------|-------------|
| **Hero** | Full-screen với gradient background và CTA |
| **Solutions** | 3 cards với hover effects |
| **Statistics** | 500+ projects, 200+ partners, 50% CO₂ reduction |
| **Contact Form** | Họ tên, Email, SĐT, Giải pháp, Message |
| **Footer** | Links + Social icons |

### Responsive Breakpoints

```css
/* Mobile */      @media (max-width: 767px)
/* Tablet */      @media (768px - 1024px)
/* Desktop */     @media (min-width: 1025px)
/* Extra Small */ @media (max-width: 479px)
```

---

## 🐛 Bug Tracking

### Recent Bugs Fixed

| Bug ID | Description | Status |
|--------|-------------|--------|
| GTH-12 | Vietnamese character encoding | ✅ Fixed |

### Report New Bug

```bash
# In Jira: Create Issue > Type: Bug
# Link to related issue: Relates to GTH-XX
```

---

## 📈 Sprint Progress

### Sprint 1 (Completed)

| Metric | Value |
|--------|-------|
| Story Points | 19 |
| Completed | 19 (100%) |
| Duration | 120 minutes |
| Status | ✅ Done |

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **Jira Project** | [GTH - Green Tech Hub](https://your-domain.atlassian.net/projects/GTH) |
| **GitHub Repo** | [GTH-Project-2026](https://github.com/TanHuy2004/GTH-Project-2026) |
| **Live Preview** | Coming soon |
| **Pull Request** | [Create PR](https://github.com/TanHuy2004/GTH-Project-2026/pull/new/feature/GTH-13-jira-integration) |

---

## 👥 Team

| Member | Role | Jira ID |
|--------|------|---------|
| [Your Name] | Developer | TBD |

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Built with HTML5, CSS3
- Managed with Jira + Git
- Deployed on GitHub Pages (coming soon)

---

**© 2026 Green Tech Hub. All rights reserved.**

# 🔄 Automated Daily GitHub Activity

An automated GitHub workflow that records a daily activity log and pushes the update directly to the repository using **GitHub Actions**.

The project demonstrates workflow automation, scheduled execution, Git operations, and continuous integration using GitHub's native automation platform.

---

## ✨ Features

- **Automated Scheduling:** Runs daily using a cron-based GitHub Actions workflow.
- **Manual Execution:** Supports on-demand execution through the GitHub Actions interface.
- **Automatic Commits:** Appends a timestamp to `daily-log.txt` and commits the change.
- **Automated Push:** Pushes the generated commit to the repository.
- **No External Server:** Runs on GitHub-hosted runners without requiring a local machine to remain active.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| GitHub Actions | Workflow automation |
| Git | Version control |
| YAML | Workflow configuration |
| Bash | Shell scripting |
| GitHub Token | Repository authentication |

## 📁 Project Structure

```text
Update/
│
├── .github/
│   └── workflows/
│       └── daily-commit.yml
│
├── daily-log.txt
│
└── README.md
```

## ⚙️ How It Works

1. GitHub Actions triggers the workflow according to its configured schedule.
2. The repository is checked out onto a GitHub-hosted Ubuntu runner.
3. A timestamped entry is appended to `daily-log.txt`.
4. Git is configured with the GitHub Actions bot identity.
5. The updated log is committed and pushed to the repository.

## ⏰ Execution Schedule

The workflow uses the following cron expression:

```yaml
15 4 * * *
```

This schedules execution every day at **04:15 UTC (09:45 AM IST)**.

The workflow can also be triggered manually using the `workflow_dispatch` event.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ayrusb/Update.git
cd Update
```

### 2. Enable workflow write permissions

Navigate to:

**Repository → Settings → Actions → General → Workflow permissions**

Select **Read and write permissions** and save the changes.

### 3. Run the workflow manually

1. Open the repository's **Actions** tab.
2. Select **Daily Commit**.
3. Click **Run workflow**.
4. Monitor the execution status.

## 📊 Activity Log

All automated entries are stored in:

```text
daily-log.txt
```

Each successful run appends a timestamped record, allowing the execution history to be tracked directly in the repository.

## 🎯 Learning Outcomes

This project provides practical experience with:

- CI/CD workflow configuration
- Cron-based task scheduling
- Git commands and automated commits
- GitHub Actions runners
- Repository permissions and authentication
- Basic Bash scripting

---

**Built with GitHub Actions · Automated with Git · Maintained on GitHub**

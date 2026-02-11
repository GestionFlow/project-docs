# Branching Strategy

## 1. Overview

This project follows a lightweight Git-based branching strategy focused on:

- Isolated feature development  
- Clear traceability to issues  
- Clean and reviewable pull requests  
- Fast and safe integration  

Each feature or bug fix is developed in its own branch and merged through Pull Requests using **Squash and Merge**.

---

## 2. Main Branches

### main
- Always stable  
- Production-ready code  
- Protected branch  

---

## 3. Feature & Bug Branches

For every new feature or bug:

- Create a new branch from `main`  
- Work only on that task in the branch  
- Merge back through Pull Request  

---

## 4. Branch Naming Convention

Format:

```

type/issue-number-short-description

```

Examples:

```

feature/23-user-dashboard
bug/41-login-crash
refactor/58-clean-task-service

```

Types:

- feature  
- bug  
- refactor  
- chore  
- docs  
- test  

---

## 5. Commit Message Convention

Format:

```

[#ISSUE_NUMBER] Short, meaningful description

```

Examples:

```

[#23] Add dashboard API endpoint
[#23] Create dashboard UI layout
[#41] Fix null pointer in login

```

Benefits:

- Easy traceability  
- Automatic linking to GitHub issues  
- Clear and readable history  

---

## 6. Pull Request Workflow

1. Create feature/bug branch  
2. Implement changes  
3. Push branch  
4. Open PR → `main`  
5. CI pipeline runs  
6. Review (if required)  
7. **Squash & Merge after approval**

---

## 7. Pull Request Guidelines

Each PR should include:

- Linked issue  
- Summary of changes  
- Screenshots or Video (if required)  
- Testing notes  

---

## 8. Branch Protection Rules

- No direct push to `main`  
- PR required for all changes  
- CI must pass  
- At least one approval (if Required)  

---

## 9. Deleting Branches

After merge:

- Delete feature/bug branch  
- Keep repository clean  

---

## 10. Hotfix Flow

For urgent production bug:

```

bug/urgent-login-fix → PR → Squash & Merge → main

```

---

## 11. Benefits

- Clean commit history  
- Easy rollback  
- Strong traceability between issues and code  
- Scales from solo developer to team environment  

---

## 12. Summary

Every change follows:

Issue → Branch → Commits → PR → Review → Squash & Merge → main

---
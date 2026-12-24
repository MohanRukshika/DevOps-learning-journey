# GitHub Actions – Beginner Guide

## 1. What is GitHub Actions?

GitHub Actions is an automation tool built into GitHub. It allows you to automatically perform tasks when something happens in your GitHub repository.

For example, whenever you push code to GitHub, GitHub Actions can automatically run tests to check whether your application is working correctly.

## 2. Why do we use GitHub Actions?

Without GitHub Actions, developers may need to manually install dependencies, run tests, build applications and deploy them after making changes.

GitHub Actions helps automate these repetitive tasks.

- Automatically run tests.
- Detect errors early.
- Build applications automatically.
- Deploy applications to servers when configured.
- Save time and reduce manual mistakes.

## 3. How does it work?

```mermaid
flowchart TD
    A[Developer pushes code] --> B[GitHub repository]
    B --> C[GitHub Actions workflow starts]
    C --> D[Install dependencies]
    D --> E[Run tests]
    E --> F{Tests passed?}
    F -->|Yes| G[Workflow succeeds]
    F -->|No| H[Workflow fails]
```

## 4. Important terms

| Term | Simple explanation |
| --- | --- |
| Workflow | A set of automated tasks defined in a YAML file. |
| Event | Something that triggers a workflow, such as a push. |
| Job | A group of steps executed on a runner. |
| Step | An individual task, such as running a command. |
| Runner | A machine that executes a job. |
| Action | A reusable component that performs a task. |

## 5. Where do we write GitHub Actions workflows?

Create a `.github/workflows` folder in the root of your project.

```text
my-project/
├── .github/
│   └── workflows/
│       └── test.yml
├── package.json
├── package-lock.json
└── src/
```

A YAML file (`.yml` or `.yaml`) tells GitHub what tasks to perform and when to perform them.

## 6. Your first workflow

This example automatically runs tests for a Node.js project whenever code is pushed to GitHub.

**File:** `.github/workflows/test.yml`

```yaml
name: Run Tests

on: push

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

### Explanation

| Instruction | What it does |
| --- | --- |
| `name` | Gives the workflow a name. |
| `on: push` | Starts the workflow whenever code is pushed. |
| `jobs` | Defines the jobs to execute. |
| `runs-on: ubuntu-latest` | Uses a GitHub-hosted Ubuntu runner. |
| `steps` | Lists tasks in execution order. |
| `uses` | Uses a reusable action. |
| `with` | Provides settings to an action. |
| `run` | Executes a terminal command. |

**Note:** This example assumes a Node.js project with a committed `package-lock.json` and a working `npm test` script. If your application is in a subfolder, configure the working directory accordingly. YAML indentation matters; use spaces rather than tabs.

## 7. How to check the workflow result

1. Commit and push your workflow file to GitHub.
2. Open your GitHub repository.
3. Click the **Actions** tab.
4. Select the workflow run.
5. Open the job to view its logs.

A green check indicates success. A red cross indicates failure. Read the failed step's logs to understand the error.

## 8. GitHub Actions and CI/CD

- **CI (Continuous Integration):** Automatically checks and tests code changes.
- **Continuous Delivery:** Keeps tested software ready for release.
- **Continuous Deployment:** Automatically releases changes that pass the required checks.

GitHub Actions can implement CI/CD workflows. The example above is a simple CI workflow; it does not deploy the application.

## 9. GitHub vs GitHub Actions

| GitHub | GitHub Actions |
| --- | --- |
| Stores and manages source code. | Automates tasks related to the code. |
| Supports collaboration and version control. | Runs workflows triggered by repository events or other configured triggers. |

## Summary

GitHub Actions helps developers automate testing, building and deployment instead of performing every task manually.

**Remember:** Event → Workflow → Job → Steps → Result

## Official documentation

- [GitHub Actions documentation](https://docs.github.com/en/actions)

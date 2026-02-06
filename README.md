# CTP

Critical Thinking Project: Source Code Management for a Distributed Development Team
Introduction

In modern software development, teams are no longer limited to working in the same physical location. Many organizations now operate with distributed teams, where developers work from different cities, countries, and time zones. Because of this change, managing source code effectively has become more important than ever. Source Code Management (SCM) helps developers track changes, collaborate efficiently, and ensure that the software remains stable and secure.

In this project, I take the role of a senior DevOps engineer working in a mid-sized software development company. The company is transitioning from a centralized development process using Subversion (SVN) to a distributed development process. To support this transition, the organization is considering adopting a Distributed Version Control System (DVCS), with Git being the main option.

This project critically evaluates centralized and distributed SCM tools, explains why Git is suitable for distributed teams, proposes an effective Git workflow, discusses CI/CD automation using GitHub Actions, outlines security best practices, and addresses a real-world Git challenge involving merge conflicts.

Task 1: Evaluation of Different SCM Tools
1.1 Centralized Version Control Systems

A centralized version control system (CVCS), such as Subversion (SVN), relies on a single central repository that stores the entire project. Developers must connect to this server to commit changes or update their code. According to Atlassian (n.d.), centralized systems work best for small teams but can become inefficient as teams grow or become geographically distributed.

One major drawback of SVN is that it creates a single point of failure. If the server is unavailable, developers cannot collaborate or commit changes. In addition, branching and merging in SVN are often complex and slow, which discourages frequent branching (Atlassian, n.d.).

Advantages of SVN

Simple structure that is easy to understand.

Centralized control over the codebase.

Clear permission management.

Disadvantages of SVN

Requires constant network access.

Slower performance for distributed teams.

Complex branching and merging.

Limited scalability.

1.2 Distributed Version Control Systems

Distributed version control systems (DVCS), such as Git, take a different approach. Each developer has a complete copy of the repository, including the full history of changes. This allows developers to work independently and commit changes locally before sharing them with others.

According to Atlassian (n.d.), Git is significantly faster than SVN because most operations are performed locally. Git also supports lightweight branching, making it easier for developers to work on multiple features at the same time. These features make Git more suitable for modern, distributed development environments.

Advantages of Git

Full offline support.

Faster performance.

Easy branching and merging.

Better collaboration for distributed teams.

Challenges of Git

Steeper learning curve for beginners.

Requires clear workflows to avoid confusion.

Despite these challenges, Git is widely adopted because it offers flexibility, speed, and strong collaboration support.

1.3 Justification for Choosing Git

For a distributed development team, Git provides clear benefits. Developers can work independently without blocking others, collaborate using pull requests, and integrate changes more efficiently. Git also integrates well with platforms like GitHub, which offer additional tools for code review, automation, and security.

Based on this analysis, Git is the most suitable SCM tool for the organization (Atlassian, n.d.).

Task 2: Implementing Git Workflows for a Team Project
2.1 Importance of a Git Workflow

Without a defined Git workflow, teams may experience confusion, frequent conflicts, and unstable code. This is especially true for distributed teams where communication is not always immediate. A clear workflow helps ensure consistency, accountability, and code quality.

2.2 Proposed Git Workflow

The workflow used in this project is based on Git Flow and GitHub’s Pull Request Workflow (Driessen, 2010; GitHub, n.d.).

Branching Strategy

main: Stable, production-ready code.

develop: Integration branch for features.

feature/*: Individual feature development.

hotfix/*: Urgent bug fixes.

2.3 Feature Development Process

A developer creates a feature branch from develop.

Changes are committed locally.

The feature branch is pushed to GitHub.

A pull request is opened.

Code is reviewed by team members.

Automated tests run.

The feature is merged after approval.

This process ensures that only reviewed and tested code reaches shared branches.

2.4 Benefits for Distributed Teams

Pull requests encourage collaboration and knowledge sharing. According to GitHub (n.d.), they also help maintain high code quality by allowing issues to be identified early.

Task 3: Automating Code Quality and Deployment
3.1 CI/CD with GitHub Actions

Continuous Integration and Continuous Deployment (CI/CD) help ensure that code changes are tested and deployed automatically. In this project, GitHub Actions is used to implement the CI/CD pipeline (GitHub, n.d.).

3.2 CI/CD Pipeline Process

The pipeline runs when:

Code is pushed to a feature branch.

A pull request is created or updated.

Pipeline Stages

Code checkout.

Dependency installation.

Unit testing.

Code quality checks.

Deployment to a staging environment.

Only code that passes all stages can be merged.

3.3 Benefits of CI/CD Automation

CI/CD automation reduces human error, improves software quality, and speeds up development cycles. It also ensures consistent testing across the team (GitHub, n.d.).

Task 4: Enforcing Security Best Practices
4.1 Security Concerns in Distributed Teams

Distributed development increases security risks, including unauthorized access and unverified changes. Therefore, strong security controls are essential.

4.2 Implemented Security Measures

Based on GitHub Security Best Practices (GitHub, n.d.):

Role-based access control.

SSH key authentication.

Branch protection rules.

Mandatory code reviews.

Signed commits for critical changes.

4.3 Auditing and Accountability

Git provides a complete history of all changes, making it easy to track who made each modification and when. This improves accountability and helps maintain the integrity of the codebase.

Task 5: Handling a Real-World Git Challenge
5.1 Merge Conflict Scenario

Two developers introduced conflicting changes into the main branch due to poor synchronization.

5.2 Resolving the Conflict

Pull the latest changes from main.

Identify conflicting files.

Resolve conflicts manually.

Test the code.

Commit and push the resolved changes.

5.3 Preventing Future Conflicts

To reduce future conflicts:

Use smaller pull requests.

Rebase frequently.

Improve communication.

Enforce branch protection rules.

Conclusion

This project demonstrates that transitioning from SVN to Git significantly improves collaboration, scalability, and security for distributed development teams. Git supports modern workflows, automation, and security practices that are essential in today’s software development environment.

By implementing structured Git workflows, CI/CD automation, and strong security controls, the organization can maintain a stable and efficient development process while supporting distributed collaboration.

References (APA Style)

Atlassian. (n.d.). Centralized vs. distributed version control. Atlassian.
https://www.atlassian.com/git/tutorials/what-is-version-control

Atlassian. (n.d.). Git vs SVN. Atlassian.
https://www.atlassian.com/git/tutorials/comparing-workflows/git-vs-svn

Driessen, V. (2010). A successful Git branching model.
https://nvie.com/posts/a-successful-git-branching-model/

GitHub. (n.d.). Understanding the pull request workflow. GitHub Docs.
https://docs.github.com/en/pull-requests

GitHub. (n.d.). GitHub Actions documentation. GitHub Docs.
https://docs.github.com/en/actions

GitHub. (n.d.). Security best practices. GitHub Docs.
https://docs.github.com/en/code-security

# FreightFlow DevOps CI/CD POC

A proof of concept showing how Git, Jenkins and Bash can make application deployment **controlled, automated, secure and traceable**, while keeping the company's existing approval rules.

This repository uses a small static web page as a learning application. The workflow is designed to be adapted later to the company's Oracle APEX application. **Nothing in this repository is real company data.**

---

## 1. The problem

Deployment today is largely manual: export the package, transfer files, import them. It is slow, easy to get wrong, and leaves no record of who did what.

## 2. What this POC demonstrates

- A push to GitHub starts the pipeline automatically (no one clicks Build).
- Bad releases are stopped **before** anything is deployed.
- The Manager approves the move to UAT. Only the CEO approves the move to Live.
- Every release is stored as a package, and every build keeps a log.
- Each deployment is verified by asking the website itself, not just by copying a file.

## 3. Environment (home lab)

| Component | Detail |
|---|---|
| Host | Windows 11 Pro with Hyper-V |
| Server | Ubuntu Server 22.04 VM |
| CI/CD | Jenkins (port 8080) |
| Web server | Nginx |
| Live site | Nginx, port 80, folder `/var/www/html` |
| UAT site | Nginx, port 8081, folder `/var/www/uat` |
| Source control | Git and GitHub |

## 4. Repository contents

| File | Purpose |
|---|---|
| `index.html` | The learning web page (the thing being deployed) |
| `version.txt` | The release number. The single source of truth for the version |
| `Jenkinsfile` | The main pipeline: validate, package, approve, deploy, verify |
| `Jenkinsfile.rollback` | Skeleton of the rollback job (see section 9) |
| `README.md` | This document |

## 5. The pipeline

```
Validate -> Package -> Approval UAT -> Deploy UAT -> Verify UAT
         -> Approval Live -> Deploy Live -> Verify Live
```

| Stage | What it does | If it fails |
|---|---|---|
| Validate | Checks that `index.html` and `version.txt` exist, and that `index.html` contains `Version <number in version.txt>` | The build stops. Nothing is deployed |
| Package | Bundles `index.html` and `version.txt` into `freightflow-<version>.tar.gz` and archives it with the build | The build stops |
| Approval UAT | Pauses until the **Manager** approves | Abort ends the build. Nothing changes |
| Deploy UAT | Copies `index.html` to `/var/www/uat` | The build stops |
| Verify UAT | Requests the page from Nginx on port 8081 and checks the version | The build is marked failed |
| Approval Live | Pauses until the **CEO** approves | Abort ends the build. Live is untouched |
| Deploy Live | Copies the same `index.html` to `/var/www/html` | The build stops |
| Verify Live | Requests the page from Nginx on port 80 and checks the version | The build is marked failed |

The file deployed to Live is the same one that was tested in UAT. Nothing is rebuilt in between.

After the stages, a `post` block records whether the build succeeded, failed or was aborted.

## 6. Roles and approvals

| Role | Can do |
|---|---|
| Developer | See builds, start builds. Cannot approve |
| Manager | Approve the move to UAT |
| CEO | Approve the move to Live |

- Approval is limited per gate with the `submitter` option of the Jenkins `input` step.
- Roles are enforced with Jenkins matrix-based security.
- The lab uses practice accounts only.
- **Known limit:** Jenkins administrators can approve either gate. The number of administrators should be kept small.

## 7. How to make a release

1. Edit **both** `version.txt` and `index.html` to the same new version number.
2. Commit and push to the `main` branch.
3. Jenkins checks GitHub about every 2 minutes (Poll SCM) and starts a build.
4. The Manager approves at **Approval UAT**. Check the UAT site (port 8081).
5. The CEO approves at **Approval Live**. Check the Live site (port 80).

If the two files disagree, Validate fails and nothing is deployed.

## 8. Tests performed

| Test | Result |
|---|---|
| Good release, both files agree | All stages passed, site updated |
| Bad release, files disagree | Validate failed, deployment blocked |
| Nginx stopped during a release | Verify failed, because Deploy alone cannot see a dead web server |
| Developer tries to approve | Refused |
| Abort at a gate | Build ended as `ABORTED`, site unchanged |
| Release to UAT only | UAT updated, Live unchanged |
| Release approved by CEO | Live updated |
| Old release restored to UAT by hand | UAT showed the earlier version |

## 9. Recovery and rollback

Every release is stored as a package with its build. An earlier release was restored to UAT **manually** by extracting its package and copying `index.html` back. This proves recovery is possible.

An automated rollback job (`Jenkinsfile.rollback`, with a version parameter) is **started but not finished**. Today it only reads a version number. The planned stages are: find the package, approval, restore, verify.

## 10. Incident notes

**Apache took port 80 after a VM restart.** Apache was installed and set to start at boot. After the VM restarted, Apache took port 80 before Nginx, so Nginx failed to start. Fix: stop Apache, start Nginx, and disable Apache at boot (`systemctl disable apache2`). Lesson: a perfect release can still fail because of the server, so Verify stages and server checks matter.

## 11. Known limitations

- The learning application is a static web page, not an Oracle APEX application.
- A Jenkins gate waits as long as it takes. A long UAT wait leaves a build paused.
- Packages are created before approval, so a package can exist for a release that was never deployed.
- The repository is currently public. It must be private before any real company file is added.
- No credentials are used yet. They will be needed for database connections.
- Rollback is manual, and the automated version is unfinished.

## 12. Next steps

1. Obtain a sanitized sample Oracle APEX export, and learn its structure.
2. Identify the database objects and SQL scripts deployed with each release.
3. Verify the Oracle tooling (for example SQLcl), connectivity and version compatibility.
4. Deploy to an isolated test environment only. Never touch production without explicit approval.
5. Complete the automated rollback job.
6. Make the repository private and add secure credential handling.

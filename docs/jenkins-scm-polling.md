# Jenkins SCM Polling

Jenkins monitors the GitHub main branch using SCM polling.

The Jenkinsfile configures polling at approximately one-minute intervals:

pollSCM('H/1 * * * *')

When a new commit is detected, Jenkins automatically starts the CI/CD pipeline.

Automatic CI/CD verification test - December 24, 2026

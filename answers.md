# DevOps Assignment 1

## Part 1

### Task 1
1. Release every 3 months in the traditional way that means changes pile up into a big, risky release; bugs are hard to trace and feedback is late but devops solve this issue by Small, frequent releases through an automated CI/CD pipeline
2. Ops blaming devs after the fail release as both teams hide their mistakes but devops sort it by putting these together since day one so they work together and be transparent about the mistakes and fixes 

### Task 2
1. Plan: GitHub Issues
2. Code: Git
3. Build: Docker
4. Test: pytest
5. Release: GitHub Actions
6. Deploy: Ansible
7. Operate: systemd (systemctl)
8. Monitor: journalctl

### Task 3
Culture
Shared ownership and no blame between Dev and Ops.

Automation
Automate builds,tests, deploys and infrastructure.

Lean
Work in small batches and limit work in progress.

Measurement 
Decide with data, not opinions.

Sharing
Share knowledge,tools and feedback openly.
### Task 4

1. Deployment frequency 
2. Lead time for changes
3. Change failure rate 
4. Time to restore service (MTTR)


Automated test that fails a push within minutes: Feedback, because the developer learns about the problem quickly
Blameless review after an outage: Continual learning, because the team improves from failure
Small daily releases: Flow, because work moves quickly to users in small batches




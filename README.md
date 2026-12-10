#GitHub Actions Practice


## Concepts

## 1. workflows
#CI / CD : Continuous Integration and continuous development

Code ----push(Github)---code build(Docker)----test(QA)---Deployement---EndUser(app)

CI: code----build---Test
CD: Deployement----monitor
If we want to continue running this CICD pipeline so we need Automation Tools
Automation tools: Jenkins (very popular in 2024)
Circle CI (still popular but very few adoption)
Microsoft purchased GitHub 
GitHub CICD tool : GitHub Actions (popular) Only for CI
Competition of GitHub is GitLab CICD Only for CI
Only do the CD is :ArgoCD(Kubernetes related Deployment)

What we make in GitHub Action:
1.	Workflow: where pipeline is define 
2)job: In workflow every stage called 
In job 3)steps ex.code push 
4)Actions(automate the commands- pre defind)
Ex. action docker


.yml = in .yml file we write workflow ,jobs , steps and Actions syntax key: value


To create a GitHub actions workflow you need a folder called '.github/workflows'

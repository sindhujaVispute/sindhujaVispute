<!-- Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Sindhuja%20Vispute&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=MLOps%20%7C%20DevOps%20%7C%20Cloud&descSize=20&descAlignY=60" alt="Sindhuja Vispute banner"/>
 
<!-- Animated headline -->
<p align="center">
  <a href="https://github.com/sindhujaVispute">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2DD4BF&center=true&vCenter=true&width=700&lines=I+take+ML+models+from+notebook+to+production;I+automate+everything+with+CI%2FCD;I+ship+models+in+Docker+containers;I+track+experiments+and+version+models;I+build+serverless+pipelines+on+AWS" alt="Typing animation"/>
  </a>
</p>
 
<p align="center">
  <a href="https://www.linkedin.com/in/sindhuja-vispute-65a0aa24b/"><img src="https://img.shields.io/badge/Let's_connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Domain-MLOps_%7C_DevOps_%7C_Cloud-2DD4BF?style=for-the-badge" alt="Domain"/>
  <img src="https://img.shields.io/badge/Based_in-Pune,_India-orange?style=for-the-badge" alt="Pune"/>
</p>
 
---
 
## Who am I?
 
```python
class Sindhuja:
    role        = "MLOps / DevOps Engineer in the making"
    studying    = "B.Tech, Electrical & Computer Engineering (2027)"
    domain      = ["MLOps", "DevOps", "Cloud"]
    superpower  = "Turning ML experiments into automated, deployable systems"
    learning    = ["Kubernetes", "Terraform", "Cloud-native deployments"]
    open_to     = "MLOps / DevOps / Cloud internships and entry-level roles"
 
    def motto(self):
        return "A model isn't done until it's deployed, monitored and reproducible."
```
 
---
 
## My domain: everything that happens *after* the notebook
 
Training a model is one step. I work on the rest of the lifecycle that makes it reliable in production.
 
```mermaid
flowchart LR
    A["Data"] --> B["Train<br/>Hugging Face · TensorFlow"]
    B --> C["Track & Register<br/>MLflow"]
    C --> D["Package<br/>Docker · GHCR"]
    D --> E["Automate<br/>GitHub Actions"]
    E --> F["Deploy<br/>FastAPI · AWS Lambda"]
    F --> G["Monitor<br/>CloudWatch · SNS"]
    G -.feedback.-> A
```
 
| Stage | What I do | Tools |
|---|---|---|
| **Train** | Fine-tune and evaluate models | Hugging Face, TensorFlow, SacreBLEU |
| **Track** | Experiment tracking, model registry, versioning | MLflow |
| **Package** | Containerize services, publish images | Docker, GHCR |
| **Automate** | Test, lint, build and release on every change | GitHub Actions |
| **Deploy** | Serve models as APIs, go serverless | FastAPI, AWS Lambda, Terraform |
| **Monitor** | Alert on failures before users notice | CloudWatch, SNS |
 
---
 
## Projects, mapped to the pipeline
 
### [Customer Complaint Classification: MLOps Pipeline](https://github.com/sindhujaVispute/customer-complaint-mlops)
`Train → Track → Package → Automate → Deploy`
 
DistilBERT fine-tuned on 1,261 complaints, reaching **94.76% validation accuracy**, then wrapped in a full pipeline: MLflow registry with staging/production lifecycle, GitHub Actions CI/CD (**80% faster** with manual training triggers), Docker image on GHCR for **one-command deployment**, and a FastAPI + Swagger endpoint.
 
### AWS Serverless Document Processing & Monitoring
`Deploy → Monitor`
 
Upload a PDF to S3, Lambda calls the Groq API for an AI summary, results land in DynamoDB. CloudWatch alarms + SNS email alerts catch failures, and the whole stack is provisioned with **Terraform**.
 
## Toolbox
 
<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,c,docker,kubernetes,terraform,aws,azure,linux,githubactions,git,fastapi,flask,tensorflow,postgres,mysql,sqlite&perline=9" alt="Tech stack icons"/>
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/GHCR-181717?style=flat-square&logo=github&logoColor=white"/>
</p>
 
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" alt="footer"/>
 

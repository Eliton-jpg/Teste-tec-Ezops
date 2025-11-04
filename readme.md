# EZOps.cloud - DevOps Engineer Challenge: Entrega & Documentação

---

## **1. Overview do Desafio**

* **Backend:** Node.js (REST API)
* **Frontend:** Vue.js (SPA)
* **Provisionamento IaC:** Terraform (infraestrutura completa)
* **Orquestração:** ECS Fargate (container serverless)
* **CI/CD:** GitHub Actions, separadamente para frontend e backend
* **Cloud Integrations:** EC2, ECR, RDS (Postgres), S3+CloudFront, ACM, Route53, Security. 

---

## **2. Dockerização e Multi-Ambiente**

### **2.1 Backend**

* Criado **Dockerfile** para produção e desenvolvimento.
* Container expõe o Node.js na porta 3000, configurável por variáveis de ambiente.
* Variáveis (DB_HOST, DB_USER, DB_PASSWORD, DB_NAME etc) são injetadas via ECS (task definition).

### **2.2 Frontend**

* Criado **Dockerfile** para build estático Vue.
* (opcional) Build também pode ser feito com Docker ou Node local.

### **2.3 Docker Compose (Dev Only)**

* Docker Compose criado (opcional) para dev local com banco containerizado (Postgres 11).

---

## **3. Provisionamento AWS com Terraform**

### **3.1 VPC**

* Usado o módulo [terraform-aws-vpc](https://github.com/terraform-aws-modules/terraform-aws-vpc):
  * 2 subnets públicas, 2 privadas, NAT Gateway, Internet Gateway, NACL liberando tudo para laboratório.

### **3.2 RDS**

* Postgres 11 em subnet privada.
* Security Group do RDS só permite entrada na porta 5432 vindo do SG das ECS Tasks.
* Database provisionado via Terraform; tabelas criadas via migration SQL manual (Query Editor ou EC2 Jumpbox).

### **3.3 ECS**

* Cluster ECS Fargate, Task Definition com as variáveis do banco.
* Service do ECS associado ao Target Group do ALB na porta 3000.
* Task Definition gerenciada pelo Terraform (infra mutável, segura, auditável).

### **3.4 ALB**

* Application Load Balancer em subnets públicas.
* Health check configurado para endpoint /posts da API.

### **3.5 S3 + CloudFront + OAC**

* Bucket privado para arquivos do frontend.
* CloudFront com Origin Access Control (OAC): só a distribuição pode acessar o S3.
* Bucket policy impede toda request pública direta, só CloudFront autorizado.
* CloudFront configurado como HTTPS (SSL) + ACM, index.html como default root.
* Invalidação automática de cache após cada deploy.

### **3.6 Route 53**

* DNS publico tipo A (ALIAS para ALB, API) e CNAME (para CloudFront/app).
* DNSs no padrão do desafio: apielitonlima.exam.ezopscloud.tech, appelitonlima.exam.ezopscloud.tech.

### **3.7 Certificados (ACM)**

* Para HTTPS, ACM provisionado em us-east-1, cobrindo os domínios custom.

---

## **4. CI/CD - Github Actions**

### **4.1 Backend (API)**

Arquivo: .github/workflows/main.yml

Fluxo:

* Disparado em push no branch main.
* Builda e envia imagem Docker ao Amazon ECR.
* Atualiza Task Definition do ECS para usar nova imagem (sha), mantendo inalteradas as variáveis/infra.
* Faz Rollout da nova Revisão no ECS sem downtime.

**Principais Actions:**

* aws-actions/configure-aws-credentials@v4
* aws-actions/amazon-ecr-login@v2
* aws-actions/amazon-ecs-render-task-definition@v1
* aws-actions/amazon-ecs-deploy-task-definition@v1

### **4.2 Frontend (SPA)**

Arquivo: .github/workflows/main.yml

Fluxo:

* Disparado em push no branch main.
* Instala dependências e builda aplicativo Vue.
* Faz upload do dist/ para bucket S3, removendo arquivos obsoletos (--delete).
* Invalida cache do CloudFront após deploy.

---

## **5. Segurança e Boas Práticas**

* **Sem arquivos públicos no S3** : acesso ao frontend só via CloudFront/OAC.
* **Segredos nunca versionados** , apenas passados por secrets do Github Actions.
* **Infra toda versionada, reproduzível e auditável via Terraform.**
* Mapeamentos DNS com Route53: nomes legíveis e corporativos.

---

## **6. Integração do deploy e troubleshooting**

* Os pipelines **NÃO alteram variáveis sensíveis** existentes no ECS: todas as configs (DB_HOST, DB_USER...) vêm do Terraform.
* Para alterar variáveis, sempre rodar terraform apply antes do próximo deploy.
* Migrations de banco rodadas via EC2 jumphost ou AWS RDS Query Editor.
* Erros comuns como 403 S3/CloudFront resolvidos ajustando propagação de registros.

---

## **7. O que foi entregue**

* Dockerfiles de backend/frontend.
* Docker Compose para dev local.
* Repositórios separados (frontend/back/infra).
  * https://github.com/Eliton-jpg/rest-api-ezops-test
  * https://github.com/Eliton-jpg/vuejs-ezops-test
  * https://github.com/Eliton-jpg/infra(privado)
* Infraestrutura completa, modularizada e comentada em Terraform.
* Workflows Github Actions para CI/CD.
* Scripts para build e deploy.
* Documentação clara e objetiva para troubleshooting e apresentação técnica.

---

## **8. Como rodar e auditar**

**Provisionar tudo**

```bash
terraform init
terraform apply
```

**Criar tabelas (manual/cloud):**

Via RDS Query Editor/EC2 Bastion:

```bash
create schema blog;
create table blog.post (id serial primary key, title text not null, content text not null, date timestamp default now());
```

**Deployar backend**

* Push branch main do repo API
* CI realiza build, push, rollout ECS usando image nova.

**Deployar frontend**

* Push main no repo front
* CI builda Vue, sobe no S3, faz invalidation

**Testar**

* Backend: apielitonlima.exam.ezopscloud.tech/posts
* Frontend: appelitonlima.exam.ezopscloud.tech

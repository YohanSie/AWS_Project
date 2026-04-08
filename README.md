# 💊 Plataforma de Distribuição Farmacêutica na AWS

## 📌 Sobre o Projeto

Este projeto tem como objetivo a criação de uma arquitetura em nuvem utilizando serviços da AWS para uma empresa distribuidora farmacêutica (modelo B2B).

A empresa atua como um hub de distribuição, fornecendo medicamentos e produtos para farmácias e outras empresas. A proposta é substituir a infraestrutura local (on-premise) por uma solução em nuvem, visando principalmente a **redução de custos**, **escalabilidade** e **eficiência operacional**.

---

## 🎯 Objetivos

* Reduzir custos com infraestrutura física
* Eliminar necessidade de manutenção de servidores locais
* Garantir escalabilidade automática conforme demanda
* Melhorar a disponibilidade do sistema
* Utilizar boas práticas de computação em nuvem

---

## 🏗️ Arquitetura da Solução

A arquitetura do sistema é composta pelos seguintes serviços da AWS:

### 🔹 AWS Elastic Beanstalk

Responsável por hospedar a aplicação web da distribuidora.

* Gerencia automaticamente servidores e deploy
* Permite escalabilidade automática (Auto Scaling)
* Reduz esforço operacional

---

### 🔹 Amazon RDS

Banco de dados relacional da aplicação.

* Armazena:

  * Pedidos
  * Clientes
  * Estoque
* Realiza backups automáticos
* Reduz necessidade de administração manual

---

### 🔹 Amazon S3

Serviço de armazenamento de arquivos.

* Armazena:

  * Imagens de produtos
  * Documentos
* Alta durabilidade
* Baixo custo

---

## 🔄 Fluxo da Aplicação

1. Clientes (farmácias/empresas) e funcionários acessam o sistema via internet
2. A aplicação é processada pelo Elastic Beanstalk
3. Os dados são armazenados no Amazon RDS
4. Arquivos e imagens são armazenados no Amazon S3

---

## 💰 Redução de Custos

### Antes (On-Premise)

* Servidores físicos
* Alto consumo de energia
* Manutenção constante
* Equipe dedicada

### Depois (AWS)

* Pagamento por uso
* Escalabilidade sob demanda
* Sem manutenção física
* Serviços gerenciados

---

## 🚀 Benefícios

* ✔ Escalabilidade automática
* ✔ Alta disponibilidade
* ✔ Redução de custos operacionais
* ✔ Segurança e confiabilidade
* ✔ Facilidade de manutenção

---

## 🧰 Tecnologias Utilizadas

* AWS Elastic Beanstalk
* Amazon RDS (MySQL/PostgreSQL)
* Amazon S3

---

## 📊 Possíveis Melhorias Futuras

* Implementação de Load Balancer
* Uso de CloudFront (CDN)
* Monitoramento com CloudWatch
* Autenticação com AWS Cognito
* Arquitetura serverless (Lambda + API Gateway)

---

## 👨‍💻 Autor

**Yohan Siedschlag**
Estudante de Desenvolvimento de Sistemas

---

## 📎 Observações

Este projeto tem fins educacionais, com foco na aplicação prática de conceitos de computação em nuvem utilizando AWS.

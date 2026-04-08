# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 08/04/2026  
Empresa: Abstergo Industries  
Responsável: Yohan Siedschlag  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos, substituindo a infraestrutura local (on-premise) por soluções em nuvem mais eficientes, escaláveis e econômicas.

## Descrição do Projeto
A empresa atua como uma distribuidora farmacêutica (hub de distribuição), fornecendo produtos para farmácias e outras empresas. Atualmente, possui um sistema web para gerenciamento de pedidos, clientes e estoque, operando em infraestrutura local, o que gera altos custos com manutenção, energia, hardware e equipe técnica.

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos:

---

### Etapa 1: 
- Nome da ferramenta: AWS Elastic Beanstalk  
- Foco da ferramenta: Hospedagem e gerenciamento da aplicação web  
- Descrição de caso de uso:  
O AWS Elastic Beanstalk será utilizado para hospedar a aplicação web da distribuidora farmacêutica, responsável por gerenciar pedidos, clientes e produtos. A ferramenta permite realizar o deploy de aplicações de forma simplificada, automatizando o provisionamento de servidores, balanceamento de carga e escalabilidade. Com isso, elimina-se a necessidade de gerenciamento manual de infraestrutura, reduzindo custos operacionais e aumentando a eficiência.

---

### Etapa 2: 
- Nome da ferramenta: Amazon RDS (Relational Database Service)  
- Foco da ferramenta: Banco de dados relacional gerenciado  
- Descrição de caso de uso:  
O Amazon RDS será utilizado para armazenar os dados da aplicação, como pedidos, clientes, produtos e controle de estoque. Por ser um serviço gerenciado, ele automatiza tarefas como backups, atualizações e manutenção, reduzindo a necessidade de administração manual. Isso resulta em menor custo com equipe especializada e maior confiabilidade no armazenamento de dados.

---

### Etapa 3: 
- Nome da ferramenta: Amazon S3 (Simple Storage Service)  
- Foco da ferramenta: Armazenamento de arquivos e dados estáticos  
- Descrição de caso de uso:  
O Amazon S3 será utilizado para armazenar arquivos estáticos da aplicação, como imagens de produtos, documentos e possíveis notas fiscais. Esse serviço oferece alta durabilidade e escalabilidade com baixo custo, sendo uma alternativa muito mais econômica do que o armazenamento em servidores locais.

---

## Conclusão
A implementação das ferramentas AWS na empresa Abstergo Industries tem como resultado esperado a redução significativa de custos operacionais, eliminando gastos com infraestrutura física, manutenção e energia. Além disso, proporciona maior escalabilidade, segurança e disponibilidade dos sistemas.

Com o uso do Elastic Beanstalk, RDS e S3, a empresa passa a operar com uma arquitetura moderna baseada em computação em nuvem, pagando apenas pelos recursos utilizados. Recomenda-se a continuidade da utilização dessas ferramentas e a adoção futura de novos serviços AWS, como monitoramento e segurança avançada, para aprimorar ainda mais os processos da empresa.

## Anexos

### Diagrama

![Diagrama da Arquitetura](diagrama-arquitetura.png)

### Docs

- [Documentação Amazon RDS](https://docs.aws.amazon.com/rds/)
- [Documentação Amazon S3](https://docs.aws.amazon.com/s3/)
- [Documentação Amazon Elastic Beanstalk](https://docs.aws.amazon.com/pt_br/elastic-beanstalk/)

Assinatura do Responsável pelo Projeto:

Yohan Siedschlag

# Desafio-AWS-CloudFormation

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![CloudFormation](https://img.shields.io/badge/AWS_CloudFormation-FF4F8B?style=for-the-badge&logo=amazon-aws&logoColor=white)

Este repositório documenta a prática do laboratório **Implementando sua Primeira Stack com AWS CloudFormation**, parte do bootcamp da [DIO](https://www.dio.me/). O objetivo do desafio foi provisionar recursos na nuvem de forma automatizada utilizando o conceito de Infraestrutura como Código (IaC).

## Objetivos de Aprendizagem
- [x] Compreender o paradigma de Infraestrutura como Código (IaC).
- [x] Analisar e compreender a estrutura de templates do CloudFormation (YAML/JSON).
- [x] Fazer o deploy de uma Stack no console da AWS.
- [x] Monitorar os eventos de criação e gerenciar o ciclo de vida dos recursos.

---

## Passo a Passo da Prática

### 1. Análise do Template
Iniciei o laboratório analisando o arquivo fornecido no material de apoio (`.yaml` ou `.json`). O template declara de forma declarativa quais recursos a AWS deve provisionar (ex: uma instância EC2, um bucket S3, ou configurações de rede), eliminando a necessidade de criar tudo manualmente clicando no painel.

### 2. Deploy da Stack no Console
- Acessei o serviço **CloudFormation** no console da AWS.
- Escolhi a opção **Create stack** (With new resources).
- Fiz o upload do arquivo de template (Template is ready > Upload a template file).
- Defini um nome descritivo para a Stack, como `dio-lab-primeira-stack`.

### 3. Monitoramento da Criação
Após iniciar o deploy, acompanhei a aba **Events**. É interessante notar como o CloudFormation gerencia as dependências, criando os recursos na ordem correta e exibindo o status `CREATE_IN_PROGRESS` até atingir o estado final `CREATE_COMPLETE`.

### 4. Limpeza (Clean Up)
Para garantir que os recursos não gerassem custos inesperados, finalizei a prática realizando a exclusão da Stack. O CloudFormation cuida de deletar todos os recursos vinculados de forma automática e segura, mostrando o status `DELETE_COMPLETE`.

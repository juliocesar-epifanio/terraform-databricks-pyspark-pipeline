# Automação de Infraestrutura de Dados com Terraform e Databricks

## Sobre o Projeto
Este projeto prático demonstra a estruturação de um ambiente de processamento de dados distribuído utilizando o conceito de Infraestrutura como Código (IaC). O objetivo é automatizar o provisionamento de recursos no Databricks através do Terraform, incluindo a criação de um cluster, a importação de um notebook PySpark e a configuração de um Job para processamento de streaming de dados.

## Arquitetura e Tecnologias
* Orquestração e Provisionamento: Terraform
* Plataforma de Dados: Databricks
* Linguagem e Framework: Python e PySpark
* Abordagem de Ingestão: Structured Streaming com Auto Loader (cloudFiles)

## Estrutura do Código
O projeto foi desenvolvido focando na modularização, separando os recursos e utilizando arquivos de variáveis (`.auto.tfvars`) para facilitar a manutenção:

* cluster.tf: Configura o cluster no Databricks com 1 worker, auto-encerramento após 60 minutos e a versão mais recente do Runtime LTS.
* notebook.tf: Faz a leitura do arquivo local `projeto5.py` e o envia para o diretório do usuário no workspace do Databricks.
* job.tf: Cria a tarefa que conecta o notebook ao cluster provisionado e configura notificações por e-mail para sucesso ou falha na execução.
* projeto5.py: O script principal que realiza a leitura contínua de eventos JSON em streaming, adiciona metadados de rastreamento (caminho do arquivo fonte e tempo de processamento) e grava os resultados em uma tabela gerenciada.

## Como Executar o Projeto

### Pré-requisitos
Para replicar este ambiente, é necessário possuir:
1. Terraform instalado.
2. Uma conta e um workspace ativo no Databricks.
3. Um Token de Acesso Pessoal (PAT) gerado no painel do Databricks.

### Configuração de Autenticação (Atenção às Credenciais)
**Aviso:** Nunca exponha suas credenciais no código-fonte. Exporte as variáveis de ambiente no seu terminal com as informações do seu workspace antes de aplicar o Terraform.

Para sistemas Linux/Mac:
```bash
export DATABRICKS_HOST="https://<SUA_URL_DO_WORKSPACE_AQUI>"
export DATABRICKS_TOKEN="<SEU_TOKEN_PESSOAL_AQUI>"
# ✅ Projeto: Instância Gerenciada de Banco de Dados – Microsoft Azure

## 🧠 Resumo do Lab

Este repositório documenta minha experiência prática durante o laboratório de **Instância Gerenciada de SQL no Azure**, parte da trilha de aprendizado da DIO. O objetivo foi aplicar os conceitos aprendidos, configurar uma instância funcional e registrar todo o processo de forma clara e técnica, utilizando o GitHub como ferramenta de documentação.

---

## 🎯 Objetivos do Desafio

- Aplicar os conceitos de banco de dados em nuvem com foco no Azure  
- Criar e configurar uma Instância Gerenciada de SQL  
- Testar conectividade e segurança  
- Documentar o processo técnico com Markdown  
- Compartilhar conhecimento por meio de repositório público  

---

## 🛠️ Etapas Realizadas

### 1. Criação da Conta Azure  
Utilizei o plano gratuito do Azure for Students para realizar o laboratório sem custos.

---

### 2. Provisionamento da Instância Gerenciada de SQL

- **Grupo de Recursos**: `sql-lab-grupo`  
- **Região**: Brazil South  
- **Nome da Instância**: `sql-managed-guilherme`  
- **Camada de Serviço**: Uso Geral  
- **Geração de Hardware**: Standard Gen5  
- **vCores**: 8  
- **Armazenamento**: 32 GB  
- **Autenticação**: SQL Authentication  
- **Redundância de Backup**: Geográfica  

---

### 3. Configuração de Rede

- Rede virtual e sub-rede configuradas  
- Ponto de extremidade público: desabilitado  
- Segurança reforçada com regras de NSG (Grupo de Segurança de Rede)

---

### 4. Criação do Banco de Dados

- Banco de dados criado via portal do Azure  
- Nome: `db-guilherme-lab`  
- Fonte de dados: banco vazio  
- Ordenação: padrão SQL Server  
- Fuso horário: Brasília (UTC-3)

---

### 5. Conectividade e Testes

- Recuperação do FQDN da instância  
- Teste de conexão via SQL Server Management Studio (SSMS)  
- Validação de acesso com credenciais seguras

---

## 📚 Links Úteis

- [Guia oficial: Criar Instância Gerenciada de SQL no Azure](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-create-quickstart?view=azuresql&tabs=azure-portal)  
- [GitHub Markdown Guide](https://docs.github.com/pt/github/writing-on-github)  
- [GitHub Quick Start](https://github.com/git-guides)  
- [GitBook: Formação GitHub Certification](https://www.gitbook.com/)  

---

## ✅ Conclusão

Este desafio foi essencial para consolidar meu entendimento sobre bancos de dados em nuvem. Aprendi a configurar uma Instância Gerenciada de SQL no Azure, aplicar boas práticas de segurança e documentar todo o processo de forma técnica. Estou mais preparado para ambientes reais e para seguir rumo à certificação **Azure Database Administrator Associate**.

---

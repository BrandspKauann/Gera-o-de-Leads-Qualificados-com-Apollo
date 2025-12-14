# 🔍 Geração de Leads Qualificados com Apollo → n8n

> **Workflow de prospecção automatizada** que coleta leads qualificados diretamente do **Apollo.io**, filtra contatos válidos e estrutura os dados para uso em CRM, automações ou pipelines de vendas.

Este projeto tem foco em **integração via API, scraping controlado, normalização de dados e lógica de validação**, demonstrando domínio prático de automações no n8n.

---

## 🎯 Objetivo do Workflow

Demonstrar a capacidade de:

* Integrar APIs externas
* Automatizar prospecção B2B
* Filtrar leads qualificados
* Padronizar dados de contato
* Preparar leads para sistemas downstream (CRM, Airtable, automações)

Tudo isso com **um clique** ou gatilho automatizado.

---

## 🧠 Visão Geral do Fluxo

```
Disparo Manual
     ↓
Scraping Apollo.io (API)
     ↓
Filtro: possui e-mail?
     ↓
Normalização de Campos
     ↓
Leads Prontos para Uso
```

---

## 🧩 Descrição dos Nós

### ▶️ Manual Trigger

* Inicia o workflow ao clicar em **“Test workflow”**
* Ideal para testes, validação e execução sob demanda

---

### 🌐 Scrape Leads (HTTP Request)

* Realiza chamada HTTP para o **Apify Actor de scraping do Apollo.io**
* Parâmetros configurados:

  * Coleta de **e-mails pessoais e corporativos**
  * Limite de até **500 leads por execução**
  * Filtros por:

    * Localização (São Paulo – Brasil)
    * Tamanho da empresa
    * Status de e-mail verificado

Este nó demonstra:

* Uso avançado de **HTTP Request**
* Envio de **payload JSON**
* Integração com serviços de terceiros

---

### 🔎 Filter leads without email (IF)

* Remove automaticamente leads sem e-mail
* Garante que apenas contatos válidos avancem no fluxo

Lógica aplicada:

* Se o campo `email` **existe**, o lead continua
* Caso contrário, é descartado

---

### ✏️ Edit Fields (Set)

Responsável por **normalizar e padronizar os dados do lead**:

Campos estruturados:

* Nome
* Sobrenome
* E-mail
* Status do e-mail
* LinkedIn pessoal
* Cargo atual
* Empresa
* Site da empresa
* LinkedIn da empresa
* País e cidade

Esse passo cria um **contrato de dados limpo**, pronto para:

* Airtable
* CRM
* Pipelines de vendas
* Enriquecimento adicional

---

## 🔐 Boas Práticas Aplicadas

* Validação de dados obrigatórios
* Separação clara de responsabilidades por nó
* Normalização antes de persistência
* Estrutura reutilizável em outros projetos

---

## 🧰 Stack Utilizada

| Camada       | Tecnologia     |
| ------------ | -------------- |
| Orquestração | n8n            |
| Prospecção   | Apollo.io      |
| Scraping     | Apify Actor    |
| Integração   | HTTP Request   |
| Lógica       | IF / Set Nodes |

---

## 📐 Formulação Técnica

### 🎯 Objetivo

Maximizar a qualidade dos leads coletados.

### 🔢 Variáveis

* **N** = número total de leads coletados
* **Q** = leads com e-mail válido

### 📊 Eficiência

* Taxa de aproveitamento = Q / N

---

## 🌟 O que este projeto demonstra

* Integração real com APIs externas
* Automação de prospecção B2B
* Tratamento e validação de dados
* Organização e clareza de fluxo
* Pronto para escala e reaproveitamento

---

## ✅ Conclusão

Este workflow é uma **base sólida de prospecção automatizada**, ideal para quem deseja:

* Criar SDRs de IA
* Alimentar CRMs automaticamente
* Construir SaaS de outbound
* Demonstrar domínio técnico em integrações no n8n

> Um exemplo prático de como transformar dados brutos do Apollo em **leads prontos para ação**.

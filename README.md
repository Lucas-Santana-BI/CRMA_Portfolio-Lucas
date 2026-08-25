> ⚠️ **Aviso de Governança de Dados e Confidencialidade:** Em conformidade com a LGPD e as políticas de segurança da informação, **os dados quantitativos e indicadores apresentados neste repositório não representam os resultados oficiais da instituição**. Os números exibidos refletem um ambiente de validação gerado durante a fase de implementação e transição do CRM no ano de 2025. Nenhuma informação pessoal ou estratégica real foi exposta. Os metadados e scripts técnicos são compartilhados estritamente para fins de demonstração de competência analítica.

# 📊 Cobertura e Recorrência de Atendimentos (Sebrae CE): Dashboard Executivo

![Salesforce CRM Analytics](https://img.shields.io/badge/CRM_Analytics-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![SAQL](https://img.shields.io/badge/SAQL-Data_Query-success?style=for-the-badge)
![Data Engineering](https://img.shields.io/badge/ETL-Data_Prep-blue?style=for-the-badge)

## 📌 Visão Geral do Projeto
Este projeto é uma solução de inteligência de dados construída no Salesforce CRM Analytics para monitorar, analisar e otimizar a capilaridade dos serviços prestados pelo Sebrae às micro e pequenas empresas no estado do Ceará. 

O objetivo do painel é oferecer visibilidade sobre o cumprimento das metas de cobertura corporativa e mapear a jornada de recorrência e retenção dos clientes entre os anos de 2025 e 2026.

> **Demonstração do Dashboard:** [INSERIR AQUI O LINK PARA O SEU GIF `CRMA.gif`] para visualizar a interatividade, o mapa de calor e os medidores de meta.
---

## 👨‍💻 Escopo de Atuação (End-to-End)
Neste projeto, fui o responsável integral pelo ciclo de vida dos dados, atuando desde a extração até a visualização final para o usuário de negócios. Minhas responsabilidades incluíram:

* **Arquitetura da Base de Dados:** Estruturação, modelagem e orquestração do fluxo de dados (ETL) utilizando o Data Prep, garantindo que o modelo suportasse o volume massivo de informações operacionais da fase de transição do CRM.
* **Engenharia de Consultas (SAQL):** Elaboração de todos os scripts, cruzamentos e lógicas de negócios complexas direto no banco, garantindo performance e precisão nos indicadores de recorrência.
* **Elaboração Completa do Painel:** Design de interface (UI), usabilidade analítica (UX) e desenvolvimento integral do Dashboard executivo, traduzindo o banco de dados em métricas visuais acionáveis.

## 🎯 Desafios de Negócio Resolvidos

O projeto foi estruturado integrando engenharia de dados (ETL) e regras de negócio avançadas para responder a 4 desafios principais:

### 1. Engenharia de Dados e Unificação de Fontes (ETL)
* **O Desafio:** Consolidar e limpar uma base massiva de registros descentralizados (Projetos, Consultorias e Eventos) para criar uma tabela única e confiável de atendimentos.
* **A Solução:** Utilizando as *Receitas de Dados* (Data Prep), orquestrei um fluxo completo de transformação[cite: 2]. Mapeei nós de filtragem, junção e transformação para unificar as origens e gerar o dataset final `SEBRAE_ATENDIMENTOS_CE`, garantindo a escalabilidade do modelo[cite: 2].
 *(Insira aqui a imagem "Receita de dados.png")*

### 2. Filtragem Qualitativa de Interações
* **O Desafio:** Separar os atendimentos rápidos ou superficiais dos serviços aprofundados prestados em 2026, para medir o real impacto do suporte oferecido.
* **A Solução:** Através da linguagem SAQL, desenvolvi um filtro dinâmico que varre o dataset e exclui instrumentos básicos, como "Orientação Técnica Presencial", "Orientação Técnica a Distância", "Informação Presencial" e "Informação a Distância"[cite: 4]. Isso assegurou que os KPIs refletissem apenas interações de alto valor agregado[cite: 4].
 *(Insira aqui a imagem "SAQL 2.png")*

### 3. Análise de Retenção e Recorrência (Safra 2025 vs 2026)
* **O Desafio:** Identificar com exatidão a taxa de retorno da carteira de clientes, ou seja, descobrir quais CNPJs atendidos em 2025 retornaram para consumir serviços qualificados em 2026.
* **A Solução:** Aplicação de cruzamento de dados utilizando a função `cogroup` no SAQL[cite: 5]. O script isolou a base de 2025[cite: 3], cruzou com a base qualitativa de 2026[cite: 5] e, de forma iterativa, identificou um grupo focal de exatos **3.447 clientes recorrentes** válidos entre os dois anos[cite: 6].
 *(Insira aqui a imagem "SAQL 4.png")*

### 4. Monitoramento de Metas de Cobertura e Capilaridade
* **O Desafio:** Acompanhar em tempo real a penetração do Sebrae no estado e o atingimento de metas específicas por porte de empresa (MEI e ME+EPP).
* **A Solução:** Construção de uma interface executiva com mapa de calor geográfico para identificar gargalos municipais[cite: 1]. O dashboard monitora um volume total de **256.442 atendimentos** e **107.341 PJs** de forma fluida, com medidores de progresso (*gauges*) acompanhando as metas de MEI (45.694) e ME+EPP (60.548)[cite: 1].
 *(Insira aqui a imagem "Painel Full screen")*

---

## 🛠️ Tecnologias e Habilidades Aplicadas

* **Ambiente Analítico:** Salesforce CRM Analytics (CRMA).
* **Linguagens:** SAQL (Salesforce Analytics Query Language) para construção de scripts personalizados, transição de contextos e agrupamentos condicionais (`cogroup`, `foreach`, `generate`).
* **Engenharia de Dados (ETL):** Orquestração de fluxos (Receitas de Dados / Data Prep), unificação de entidades (Joins) e limpeza de bases.
* **Visualização:** Mapeamento de densidade geográfica e segmentação de carteira (CNAE, Porte da Empresa, Unidade Organizacional).

---

## 🎓 Formações e Certificações

* **Certificado Profissional Google Data Analytics** – Coursera / Google (2026)
* **Google Prompting Essentials (Inteligência Artificial)** – Coursera / Google (2026)
* **Business Intelligence com Power BI** – Witseed (2025)
* **Fundamentos de Python (Pandas, NumPy, EDA e ETL)** – Witseed (2025)
* **Liderança, Planejamento e Gestão de Pessoas (90h)** – Instituto Educacional Aprender (2026)
* **Excel Avançado** – Centro Educacional Brastemp (2024)

---
---
*Gostou do projeto ou tem alguma dúvida sobre os scripts e fluxos de dados? Sinta-se à vontade para conectar-se comigo!*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-santana-98251325a)
[![E-mail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lucas_santana321@outlook.com)

> ⚠️ **Aviso de Governança de Dados e Confidencialidade:** Em conformidade com a LGPD e as políticas de segurança da informação, **os dados quantitativos e indicadores apresentados neste repositório não representam os resultados oficiais da instituição**. Os números exibidos refletem um ambiente de validação gerado durante a fase de implementação e transição do CRM no ano de 2025. Nenhuma informação pessoal ou estratégica real foi exposta. Os metadados e scripts técnicos são compartilhados estritamente para fins de demonstração de competência analítica.

# 📊 Cobertura e Recorrência de Atendimentos (Sebrae CE): Dashboard Executivo

![Salesforce CRM Analytics](https://img.shields.io/badge/CRM_Analytics-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![SAQL](https://img.shields.io/badge/SAQL-Data_Query-success?style=for-the-badge)
![Data Engineering](https://img.shields.io/badge/ETL-Data_Prep-blue?style=for-the-badge)

## 📌 Visão Geral do Projeto
Este projeto é uma solução de inteligência de dados construída no Salesforce CRM Analytics para monitorar, analisar e otimizar a capilaridade dos serviços prestados pelo Sebrae às micro e pequenas empresas no estado do Ceará. 

O objetivo do painel é oferecer visibilidade sobre o cumprimento das metas de cobertura corporativa e mapear a jornada de recorrência e retenção dos clientes entre os anos de 2025 e 2026.

> **Demonstração do Dashboard:** [[Clique aqui para visualizar a interatividade, o mapa de calor e os medidores de meta.]](https://drive.google.com/file/d/1K7P3_42ZZoAkGnRPMre6NibLclr3-9xF/view?usp=drive_link) 
---

## 👨‍💻 Escopo de Atuação (End-to-End)
Neste projeto, fui o responsável integral pelo ciclo de vida dos dados, atuando desde a extração até a visualização final para o usuário de negócios. Minhas responsabilidades incluíram:

* **Arquitetura da Base de Dados:** Estruturação, modelagem e orquestração do fluxo de dados (ETL) utilizando o Data Prep, garantindo que o modelo suportasse o volume massivo de informações operacionais da fase de transição do CRM.
* **Engenharia de Consultas (SAQL):** Elaboração de todos os scripts, cruzamentos e lógicas de negócios complexas direto no banco, garantindo performance e precisão nos indicadores de recorrência.
* **Elaboração Completa do Painel:** Design de interface (UI), usabilidade analítica (UX) e desenvolvimento integral do Dashboard executivo, traduzindo o banco de dados em métricas visuais acionáveis.

## 🎯 Desafios de Negócio Resolvidos

O projeto foi estruturado integrando engenharia de dados (ETL) e regras de negócio avançadas para responder a 4 desafios principais:

### 1. Engenharia de Dados e Unificação de Fontes (ETL)
* **O Desafio:** Consolidar e limpar uma base massiva de registros descentralizados (Orientações presenciais e a distância, Consultorias e Eventos) para criar uma tabela única e confiável de atendimentos.
* **A Solução:** Utilizando as *Receitas de Dados* (Data Prep), orquestrei um fluxo completo de transformação. Mapeei nós de filtragem, junção e transformação para unificar as origens e gerar o dataset final `SEBRAE_ATENDIMENTOS_CE`, garantindo a escalabilidade do modelo.
  
 *<img width="1919" height="909" alt="Receita de dados" src="https://github.com/user-attachments/assets/09201e22-c97c-41ee-8cde-489fe894315d" />*

### 2. Regras de Negócio e Filtragem Qualitativa em SAQL
* **O Desafio:** Garantir que os KPIs corporativos contabilizassem apenas atendimentos qualificados e empresas ativas, eliminando ruídos cadastrais e interações puramente informativas.
* **A Solução:** Desenvolvimento de scripts em SAQL incorporando lógicas condicionais complexas:
  * **Qualificação de Instrumentos:** Exclusão de atendimentos do tipo `Informação a Distância` e `Informação Presencial`, e crivo para o instrumento `Feira` apenas quando o cliente constar como `Expositor`.
  * **Saneamento Cadastral:** Filtragem de contas por situação válida (`Ativa`, `Inapta`, `Pendente de Regularização` ou `Regular`), expurgando empresas baixadas, canceladas ou nulas.
  * **Validação Territorial:** Filtro de escopo estadual (`BillingState in ["Ceará", "CEARÁ"]`), contemplando a regra de exceção para o projeto digital (`Atendimento Digital URC`).

*<img width="1373" height="288" alt="SAQL 1" src="https://github.com/user-attachments/assets/7fac72eb-e776-489a-a96b-22f11e24855b" />*
*<img width="1374" height="284" alt="SAQL 2" src="https://github.com/user-attachments/assets/9fe5431a-a340-4f8e-b47a-d3d1527fea0c" />*


### 3. Análise de Retenção e Recorrência (Safra 2025 vs 2026)
* **O Desafio:** Mapear a fidelização da carteira, identificando quais clientes atendidos em 2025 retornaram para novas interações no ciclo de 2026.
* **A Solução:** Cruzamento analítico com a função `cogroup` em SAQL isolando as safras anuais e calculando a intersecção de `AccountId`, permitindo a identificação de clientes recorrentes válidos entre os períodos.

*<img width="1391" height="296" alt="SAQL 3" src="https://github.com/user-attachments/assets/b7b56fbe-c1f2-4927-8d0a-3ac63295904b" />*

### 4. Monitoramento de Metas de Cobertura e Capilaridade
* **O Desafio:** Acompanhar em tempo real a penetração territorial e a distribuição de cobertura por porte empresarial.
* **A Solução:** Dashboard analítico monitorando o total de atendimentos e o número de clientes únicos, com acompanhamento de metas em medidores executivos:
  * **Cobertura MEI:** Microempreendedores individuais atendidos.
  * **Cobertura ME + EPP:** Micro e pequenas empresas atendidas.
  * **Visão Territorial e Setorial:** Mapa de densidade municipal no Ceará e segmentação automática por divisão de atividade econômica (CNAE).

*<img width="1904" height="3432" alt="Painel_SEBRAE_CE (10)" src="https://github.com/user-attachments/assets/fe6b457f-2f31-41b5-b645-44220809269a" />*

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

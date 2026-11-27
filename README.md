# Pipeline-SQL-Power-BI-Python-
Projeto criado para avaliar a construção de complexos imobiliários em Belo Horizonte, comparando bairro a bairro custo e retorno financeiro. Foram utilizados SQL (MySQL) para o tratamento dos dados, Power BI para a apresentação e Python para navegação inteligente na base (Text-to-SQL). Um cálculo simulado de tempo de payback serviu de driver de decisão para selecionar os 5 melhores bairros entre 44 bairros elegíveis (de 177 após a limpeza da base). O bairro escolhido foi o Belvedere, com payback mediano de 8,42 anos.

# 🏢 Análise de Atratividade Imobiliária & Inteligência de Mercado — Belo Horizonte (PBH & Kaggle)

![Power BI](https://img.shields.io/badge/Power_BI-F2C94C?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

---

## 📌 Visão Geral do Projeto

Este projeto tem como objetivo avaliar **atratividade e viabilidade de investimentos imobiliários na cidade de Belo Horizonte/MG**, buscando um bairro com relação custo/retorno equilibrada. Para isso, cruzei dados públicos da Prefeitura de Belo Horizonte (PBH) com dados do mercado imobiliário (Kaggle).

A solução combina um pipeline de limpeza e normalização em SQL, um dashboard no Power BI (com matriz de risco/retorno e análise de payback) e um módulo interativo em Python com Text-to-SQL, que permite consultar o banco em linguagem natural (protótipo).

---

## 🎯 Objetivos & Problemas de Negócio

Meu objetivo foi selecionar um bairro. Para seleção ideal, precisei adaptar a amostra para se encaixar no intervalor de maior apelo comercial:
* **Preço por m2**: Optei por um intervalo entre R$ 1.000 a 50.000, pensando em imóveis de alto padrão e eliminando aluguéis, outliers extremos. 
* **Área(m2):** de 20 a menos de 360 m², aplicada em uma view SQL. O intervalo foi definido segregando a base em faixas de área e mantendo as que concentram a maior parte da oferta. O corte em 360 m² deixa de fora o pico de anúncios com exatamente 360 m², que é um tamanho padrão de lote.
* **Amostra mínima:** apenas bairros com pelo menos 20 anúncios e 10 endereços distintos.
* **Definir critério para cálculo de Payback:** CCUB de R$ 3.137,48 (Sinduscon-MG, residências de alto nível, padrão R-8, referência de setembro de 2026), 20% do valor para o terreno e aluguel de 0,5% ao mês. O cálculo não considera elevadores, ar-condicionado e outros custos adicionais.

---

## 🛠️ Tratamento da Base

| Etapa | Regra | Anúncios | Variação | Bairros |
| :--- | :---: | :---: | :---: | :---: |
| Base Bruta | -- | 5.509 | -- | -- |
| Remoção de duplicatas | mesmo endereço, preço quartos e vagas | 5.262 | -247 | -- |
| Base tratada | preço/m² de R$ 1.000 a R$ 50.000 e área de 20 a < 360 m² | 4.712 | −550 | 177 |
| Bairros elegíveis | ≥ 20 anúncios e ≥ 10 endereços distintos | 3.967 | −745 | 44 |

* Os **4.712 imóveis** são a base limpa (métrica de total apresentada nos indicadores do dashboard).
* Os **3.967 anúncios em 44 bairros** representam o ranking de oportunidades (84,2% da base limpa).

---

## 💎 Justificando Resultado

Escolhi o Belvedere. Depois das regras de negócio, cinco bairros apresentam os menores tempos de payback:

| Bairro | Payback Mediano (anos) | Preço mediano m2 | Oferta por 10k Habitantes | Oferta (anúncios) |
| :--- | :---: | :---: | :---: | :---: |
| Santo Agostinho | 7.49 | R$ 12.592,59 | 160,27 | 177 |
| Savassi | 7.57 | R$ 12.352,43 | 124,04 | 170 |
| Lourdes | 7.98 | R$ 11.266,67 | 196,39 | 347 |
| Belvedere | 8.42 | R$ 10.273,97 | 111,18 | **87** |
| Funcionários | 8,56 | R$ 10.000,00 | 249,68 | 232 |

Aqui surge a dúvida: "Por que o Belvedere e não Santo Agostinho, se o driver de decisão foi o Payback?"

Os cinco bairros têm payback próximo (de 7,49 a 8,56 anos, uma diferença de pouco mais de 1 ano), **então usei a competição como critério de desempate:**

* O Belvedere tem a menor oferta, tanto em anúncios (87, contra 170 da Savassi e 177 do Santo Agostinho) quanto por 10 mil habitantes (111,18, contra 124,04 da Savassi e 249,68 do Funcionários, cerca de 2,25x menos).
* O m² do Belvedere é cerca de 18% mais barato que o do Santo Agostinho e está em patamar próximo ao do Funcionários (R$ 10.274 contra R$ 10.000).
* **O custo da escolha:** o payback do Belvedere é 0,93 ano maior que o do Santo Agostinho (8,42 contra 7,49).

Isso é relevante porque indica que um imóvel novo no Belvedere competiria com menos imóveis anunciados. Portanto, recomendo o investimento no bairro **Belvedere**.

---
## ⚠️ Limitações
* **O payback é simulado.** Depende das premissas (CUB, 20% de terreno, aluguel de 0,5% ao mês) e não inclui custos adicionais de obra. Os valores servem para comparar bairros entre si, não como previsão de retorno.
* **Preços de anúncio, não de transação.** A base reflete valores pedidos, que podem diferir dos valores efetivamente negociados.
* **Oferta baixa pode significar baixa liquidez.** Menos concorrência é vantajosa, mas também pode indicar que o bairro tem pouca demanda ou pouco espaço para construir. Isso não foi avaliado.
* **Fatores externos não considerados:** zoneamento e restrições de uso do solo (por exemplo, as relacionadas à Serra do Curral) e critérios de localização (hospitais, escolas, mobilidade).
* **A amostra mínima exclui bairros:** apenas 44 dos 177 bairros (84,2% da base limpa) entram no ranking. Bairros com poucos anúncios ficam de fora, mesmo que possam ser boas oportunidades.
* **A recomendação depende do critério de desempate escolhido (competição).** Com outro critério (por exemplo, menor payback), o resultado seria diferente: Santo Agostinho.
* **O agente Text-to-SQL** é um protótipo que roda localmente e não teve a acurácia das respostas avaliada de forma sistemática.

---

## 🗄️ Tratamento de Dados & Engenharia em SQL

A etapa de tratamento em SQL resolveu desafios críticos de consistência de dados:

* **Resolução de Problemas de Encoding:** Trata discrepâncias de codificação (e.g., `UTF-8` vs `ISO-8859-1`/`LATIN-1`) no import e cruzamento de tabelas, eliminando caracteres corrompidos (*mojibake*) nos nomes dos bairros.
* **Padronização e Normalização de Bairros:** substituição de acentos e caracteres especiais, LOWER e remoção de pontuação para criar uma chave única de associação entre a base do Kaggle e a base oficial da PBH.
* **Views tratadas: exclusão de dados nulos e alinhamento de valores decimais, de forma que dados sem preenchimento ou irrelevantes para a decisão sejam categorizados ou filtrados no nível analítico..

---

## 📐 Modelagem de Dados & Métricas no Power BI

O modelo de dados adota a arquitetura de **Star Schema** (Esquema Estrela). O modelo de dados adota a arquitetura de **Star Schema** (Esquema Estrela). Para isso, reavaliei os relacionamentos das tabelas e criei uma tabela dimensão polida, a qual estabeleci, um relacionamento 1:Muitos (dim_Bairro -> Fato_Kaggle).

### Destaques de DAX e Engenharia de KPIs:
* **Payback Básico:** calculado com os valores do Sinduscon-MG (referência de setembro de 2026). Aplica-se individualmente a cada bairro e é a base do projeto: mede o tempo de retorno em função do capital investido.
* **Payback Mediano Cidade:** payback em escala municipal, usado como métrica de comparação entre a visão macro e a visão por bairro.
* **Payback Filtrado:** medida criada para remover outliers a partir do Payback Mediano Cidade. Considera apenas valores menores que 35, para não poluir a análise com anúncios de pouco apelo comercial.
* **Oferta 10k Habitantes:** oferta de imóveis em relação à população do bairro. Criada como critério de desempate na escolha do bairro.
* **Rankings Dinâmicos Robustos:** tabelas calculadas em variáveis DAX (FILTER + TOPN + CONCATENATEX) para identificar o #1 Bairro em Oportunidade e o #1 Bairro em Oferta, evitando empates incorretos.
---

## 🤖 Módulo Python: Text-to-SQL 

Agente em Python que converte perguntas em linguagem natural em instruções SQL, com interface em Streamlit.
* **Modelo:** DeepSeek, executado localmente via Ollama.
* **Interface Amigável:** Permite perguntas como *"Quais são os 5 bairros com menor preço por m²?"* ou *"Qual a oferta de imóveis de 3 quartos no Centro?"*.
* **Geração Automática de Queries:** mapeia a pergunta para o schema da view e exibe a query SQL gerada e o resultado.
* **Uso pretendido:** facilitar consultas pontuais sem depender de escrever SQL. É um protótipo local, sem avaliação sistemática de acurácia.

---
## 📊 Estrutura do Dashboard (Power BI)

* **Página 1 — Overview Macro:** 
  * KPIs principais (`Total de Imóveis`, `Preço Mediano m²`, `Payback Mediano Cidade`, `#1 Bairro em Oferta`, `#1 Bairro em Oportunidades`).
  * Matriz de Atratividade (*Preço do m² x Payback*).
  * Oferta de Imóveis x Qtd. Quartos
  * Ranking dos Top 5 Bairros com menor tempo de payback (Oportunidades) vs maior tempo (Riscos).
* **Página 2 — Análise de Valor por Bairro:**
  * Filtro lateral dinâmico por Bairro.
  * KPIs principais (`Qtd. Imóveis x Oferta per 10k Habitantes`, `Área mediana dos imóveis  m²`, `Preço mediano m²`, `Tempo mediano de Payback`).
  * Distribuição por tipologia de quartos (1, 2, 3 e 4+ quartos).
  * Custo do m² por quantidade de quartos.
  * Quantidade de imóveis por faixas de preço de m².
  * Custo mediano do m2 por padrão de vaga de garagem.

---

### 🎯 Principais Desafios

1. **Padronização e Tratamento em Pipeline (Power Query / SQL):**
   * Padronização de nomes de bairros utilizando *Capitalize Each Word* para alinhamento entre as bases do IBGE/PBH e dados extraídos via Web Kaggle.
   * Encontrar e remover mojibakes para normalização das 2 fontes principais (dados da Prefeitura de Belo Horizonte e tabela fato de imóveis a venda - Kaggle)

2. **Centralização de Regras de Negócio e Otimização DAX:**
   * ** Critério para escolha de Bairro ideal.
      * Limites de preço por m² para a análise.
      * Faixa de area_m2 para avaliação (20 a menos de 360 m²)
      * Balanço entre oferta de imóveis por 10 mil habitantes e custo do m².
   * Criação do repositório dedicado `_Medidas` para isolar toda a camada de cálculo.
  
3. **Migração para Star Schema ($1 : N$):**
   * **Existência de tabelas relacionais intermediárias que geravam ambiguidades nos relacionamentos e duplicidades de registros.
   * **Remoção de atributos de oferta (`tipo_imovel` e `tipo_negocio`) da dimensão geográfica para garantir a estrita relação $1:N$ sem quebra de cardinalidade por bairros duplicados.
   * **Solução:** Consolidação das informação na tabela dimensão mestre `dBairro` (Lado $1$) conectada diretamente à tabela de anúncios `fato_Kaggle` (Lado $N$).

---

## 📸 Prints do Projeto.

* ** SQL: Tratamento de Mojibakes:**

<img width="913" height="466" alt="Tratamento de erros de encoding" src="https://github.com/user-attachments/assets/eb0fe15d-a8df-4e7a-9ae2-6d6e5bb7b090" />

---

* ** SQL: Tratamento de Mojibakes:**

<img width="1036" height="444" alt="Normalização de nomes de bairro em cruzamento de tabelas (Kaggle x PBH)" src="https://github.com/user-attachments/assets/6e464a55-0877-439a-9ca4-589af89cbbf5" />

---

* ** Power BI: Apresentação dos relacionamentos (Star Schema):**

<img width="1583" height="866" alt="Star Schema PBH" src="https://github.com/user-attachments/assets/243ef430-8820-480a-9841-fe5d5f49badd" />

---

* ** Power BI: Segregação das tabelas e Medidas:**

<img width="320" height="373" alt="Segregação de tabelas e apresentação de medidas utilizadas" src="https://github.com/user-attachments/assets/e3bcadc6-5a41-4713-94dc-da326c8094f1" />

---

* ** Dashboard Power BI: Overview Macro:**

<img width="1321" height="741" alt="{B708F8F4-EBBE-498A-9DC0-95F18330E8DA}" src="https://github.com/user-attachments/assets/67e40c4f-c94a-4b55-a710-5ee2de841068" />


---

* ** Dashboard Power BI: Overview Bairro:**

<img width="1317" height="740" alt="{DEE952FB-B463-428D-B5BB-D00B73DB2FF4}" src="https://github.com/user-attachments/assets/9aa0407a-bee0-4fca-ba9e-93191e08f3b4" />

---

* ** Python: Agente Imobiliário com UI Streamlit:**

<img width="1486" height="658" alt="print agente de ia streamlit" src="https://github.com/user-attachments/assets/6c9f8f28-4360-4d3f-86db-bf0917138d62" />

---

## 🚀 Como Executar o Projeto

1. **SQL / Banco de Dados:**
   * Execute os scripts da pasta `/sql` para criar a estrutura do banco e processar o tratamento de encoding e normalização das chaves de bairros.
2. **Power BI:**
   * Abra o arquivo `.pbix` localizado em `/powerbi` e atualize a conexão com o banco SQL local/servidor.
3. **Módulo Text-to-SQL (Python):**
   * Instale as dependências com `pip install -r requirements.txt`.
   * Configure suas credenciais de acesso no arquivo `.env`.
   * Execute `python app.py` para abrir a interface interativa de consulta.

---

## ✉️ Contato

Projeto desenvolvido por **Bernardo Samôr**  
🔗 [LinkedIn](https://www.linkedin.com/in/bernardosamor/) | 🐙 [GitHub](https://github.com/bernardosamor)

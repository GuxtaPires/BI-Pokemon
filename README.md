<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Pok%C3%A9dex%20Analytics&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Business%20Intelligence%20%7C%20Power%20BI%20%7C%20Power%20Query%20%7C%20DAX%20%7C%20Pok%C3%A9API&descAlignY=62&descSize=16" width="100%" alt="Pokédex Analytics"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-Analytics-813dd1?style=for-the-badge&logo=powerbi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power_Query-ETL-813dd1?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
  <img src="https://img.shields.io/badge/DAX-Data_Analysis-813dd1?style=for-the-badge&logo=powerbi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pok%C3%A9API-REST_JSON-813dd1?style=for-the-badge&logo=pokeapi&logoColor=white"/>
</p>

<p align="center">
  <b>Projeto de Business Intelligence desenvolvido no Power BI integrando dados públicos da PokéAPI (das nove gerações) para exploração analítica e visual inspirada na Pokédex.</b>
</p>

---

## 📌 Sobre o projeto

O **Pokédex Analytics** é um projeto de Business Intelligence desenvolvido no **Power BI**, com o objetivo de explorar, analisar e visualizar informações do universo Pokémon por meio de uma experiência interativa inspirada na Pokédex.

O projeto contempla os Pokémon da **Pokédex Nacional**, abrangendo as nove gerações, transformando dados obtidos diretamente da [PokéAPI](https://pokeapi.co/) ([documentação v2](https://pokeapi.co/docs/v2)) em informações visuais, comparativos e indicadores analíticos.

Além da experiência visual, o desenvolvimento aplica conceitos de engenharia e análise de dados de ponta a ponta, desde a extração via API REST e tratamento no Power Query até a modelagem dimensional e criação de medidas em DAX. *(Status atual: 🚧 Em desenvolvimento — etapa de estruturação da fonte de dados e integração com a PokéAPI).*

---

## 🎯 Objetivos

- Construir uma base de dados integrada consumindo uma API REST externa (PokéAPI).
- Aplicar processos de ETL, paginação, tratamento e limpeza de JSON utilizando Power Query (Linguagem M).
- Desenvolver um modelo de dados relacional estruturado (tabelas fato e dimensão).
- Criar indicadores, rankings e métricas comparativas utilizando DAX.
- Explorar características, atributos base, tipagens e cadeias evolutivas das nove gerações de Pokémon.
- Desenvolver dashboards interativos com foco em experiência do usuário (*UI/UX*) e *storytelling* com dados.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Power BI Desktop** | Modelagem de dados e desenvolvimento dos dashboards interativos |
| **Power Query (M)** | Extração de dados da API REST, tratamento, expansão de registros JSON e ETL |
| **DAX** | Criação de medidas, rankings e indicadores analíticos |
| **PokéAPI (v2)** | Fonte oficial de dados públicos sobre Pokémon, atributos, tipos e evoluções |
| **Git & GitHub** | Controle de versão e documentação do portfólio |

---

## 🏗️ Arquitetura e estrutura

O projeto segue um fluxo estruturado de ETL até a camada visual, organizando o dashboard em quatro áreas analíticas principais:

- **Pokédex Nacional:** Catálogo interativo com identificação por número e nome, sprites/imagens, classificação por tipo e filtros dinâmicos por geração e características.
- **Análise de Atributos:** Avaliação e comparação dos seis atributos base (*HP, Attack, Defense, Special Attack, Special Defense e Speed*), rankings e indicadores de desempenho.
- **Análise de Tipos:** Distribuição quantitativa por tipagem primária e secundária, comparativo entre categorias e análise de efetividade e fraquezas.
- **Evoluções:** Mapeamento das cadeias e estágios evolutivos com comparativo de ganho de atributos entre as formas.

<pre>
pokedex-analytics/
├── powerbi/
│   └── pokedex-analytics.pbix  # Arquivo principal do relatório e modelo de dados Power BI
├── images/                     # Capturas de tela e recursos visuais do dashboard
└── README.md                   # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para abrir, explorar ou editar o projeto localmente, é necessário ter:

- **Microsoft Power BI Desktop** instalado (sistema operacional Windows).
- Conexão com a internet para atualização das consultas via **PokéAPI** (`pokeapi.co`) no Power Query.
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/pokedex-analytics.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd pokedex-analytics
</pre>

### 3. Abra o relatório no Power BI Desktop

Abra o arquivo `.pbix` no **Power BI Desktop** para navegar pelas páginas do dashboard, inspecionar as etapas de transformação no **Editor do Power Query** e explorar as medidas **DAX**. Caso deseje atualizar os dados diretamente da fonte, clique em **Atualizar** na faixa de opções inicial.

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos essenciais de Business Intelligence e Engenharia de Dados:

- Consumo e paginação de APIs REST em formato JSON utilizando **Power Query (M)**.
- Processos de ETL (Extração, Transformação e Carga) e tratamento de estruturas aninhadas.
- Modelagem dimensional (Star Schema) e definição de relacionamentos no Power BI.
- Desenvolvimento de cálculos dinâmicos e métricas de comparação em **DAX**.
- Design de dashboards interativos, navegação intuitiva e *storytelling* com dados.

---

## 🔮 Possíveis evoluções

- Finalização completa das quatro páginas analíticas e integração de todas as cadeias evolutivas e formas regionais/alternativas.
- Adição de simulador interativo de batalha ou calculadora de efetividade entre tipos utilizando medidas DAX e segmentadores.
- Publicação do dashboard no **Power BI Service** com link público para interação direta via navegador.
- Inclusão de análises de movimentos (*moves*), habilidades (*abilities*) e estatísticas competitivas.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para fins educacionais e de portfólio utilizando dados públicos da PokéAPI. Pokémon e suas respectivas propriedades pertencem aos seus detentores de direitos autorais.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>

# 💼 LPS Jobfinder — Artefato de Engenharia de Domínio

> Modelagem de Linhas de Produtos de Software aplicada a um projeto real de plataforma de vagas de emprego.

---

## 📌 Sobre o projeto

Este repositório apresenta um **artefato de engenharia de domínio** desenvolvido como parte de uma atividade de extensão do curso de **Engenharia de Software da Estácio**.

O projeto utiliza o **Jobfinder** — uma plataforma web de divulgação e busca de vagas de emprego desenvolvida pelo próprio autor — como **produto base** de uma Linha de Produtos de Software (LPS), demonstrando na prática os conceitos de variabilidade, reuso, engenharia de domínio e engenharia de aplicação.

🔗 **Projeto base (Jobfinder):** https://landing-page-work.netlify.app  
🔗 **Artefato LPS (este projeto):** https://seu-usuario.github.io/lps-jobfinder

---

## 🎯 Objetivo

Demonstrar como um sistema existente pode servir como núcleo de uma família de produtos de software, identificando:

- As **features comuns** a todos os produtos (núcleo reutilizável)
- As **features variáveis** configuráveis por nicho de mercado
- A distinção entre **engenharia de domínio** e **engenharia de aplicação**

---

## 🗂️ Família de produtos modelada

| Produto | Nicho | Diferencial |
|---|---|---|
| **Jobfinder** *(base)* | Vagas gerais | Todas as categorias e estados |
| **TechFinder** | Tecnologia | Filtro por linguagem/stack |
| **HealthFinder** | Saúde | Filtro por especialidade médica |
| **FreelanceFinder** | Freelancers | Contrato por hora/projeto |

---

## ⚙️ Features modeladas

### Núcleo comum (todas os produtos)
- Listagem de vagas
- Cadastro de candidato
- Envio de vaga por empresa
- Página de contato
- Blog de artigos
- Estatísticas da plataforma

### Features variáveis (por produto)
| Feature | Jobfinder | TechFinder | HealthFinder | FreelanceFinder |
|---|:---:|:---:|:---:|:---:|
| Filtro por estado | ✅ | ✅ | ✅ | ❌ |
| Filtro por categoria geral | ✅ | ❌ | ❌ | ❌ |
| Filtro por tecnologia/stack | ❌ | ✅ | ❌ | ❌ |
| Filtro por especialidade médica | ❌ | ❌ | ✅ | ❌ |
| Modalidade CLT/PJ | ✅ | ✅ | ✅ | ❌ |
| Contrato por hora/projeto | ❌ | ❌ | ❌ | ✅ |
| Flag home office | ✅ | ✅ | ❌ | ✅ |

---

## 🏗️ Engenharia de domínio vs. engenharia de aplicação

### Engenharia de domínio — o que foi feito no Jobfinder
O Jobfinder representa o trabalho de engenharia de domínio: a construção do núcleo reutilizável da família, incluindo a estrutura base (navbar, footer, cards de vaga), os componentes de listagem, o formulário de envio de vagas, a seção de depoimentos, o blog e a identidade visual.

### Engenharia de aplicação — configuração por produto
Cada produto derivado (TechFinder, HealthFinder, FreelanceFinder) seria gerado a partir do núcleo, configurando apenas os pontos de variação: filtros específicos do nicho, campos customizados, tipos de contrato, paleta de cores e conteúdo textual.

---

## 📊 Métricas

| Indicador | Valor |
|---|---|
| Produtos na família | 4 |
| Features comuns | 6 |
| Features variáveis | 7 |
| Reuso estimado | ~70% |

---

## 🛠️ Tecnologias utilizadas

- HTML5
- CSS3 (variáveis CSS, grid, flexbox)
- JavaScript (vanilla)
- Google Fonts (DM Sans + Syne)

---

## 📁 Estrutura do repositório

```
lps-jobfinder/
└── index.html   # Artefato completo (modelo de variabilidade + mockup)
└── README.md    # Documentação do projeto
```

---

## 👤 Autor

**Leonardo Irineu**  
Curso de Engenharia de Software — Estácio  
Atividade de Extensão — Linhas de Produtos de Software

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.

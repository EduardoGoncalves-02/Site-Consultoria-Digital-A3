# 🚀 Elha, aconselha — Consultoria em Transformação Digital

[![Acessar Aplicação](https://img.shields.io/badge/GitHub%20Pages-Acessar%20Aplicativo%20Online-2ea44f?style=for-the-badge&logo=github)](https://eduardogoncalves-02.github.io/Site-Consultoria-Digital-A3/)

> **Diagnóstico 360º de Maturidade Digital (ERP, CRM, Nuvem e IA)**, desenvolvido como apoio estratégico ao Plano de Modernização e Transformação Digital da **VarejoAtivo** (Avaliação A3).

---

## 👥 Especialistas Responsáveis (Equipe 03)

* **Andriele de Oliveira Antunes**
* **Douglas de Almeida Ruver**
* **Eduardo Daniel Gonçalves Pereira**
* **Gustavo Leão da Silva**
* **João Henrique Marchetto Vieira**

**Informações Acadêmicas:**
* **Unidade Curricular:** Exploração Digital e Fundamentos Tecnológicos (Objetos de Conhecimento 05 e 06)
* **Docentes:** Clarissa Carneiro Mussi e Rodrigo Brandelero

---

## 🎯 1. O Problema Empresarial e Objetivo do Aplicativo

Muitas organizações de médio porte, a exemplo da **VarejoAtivo** (rede com 12 lojas físicas, operação de e-commerce e cerca de 220 colaboradores), reconhecem a urgência da modernização tecnológica, mas enfrentam gargalos operacionais críticos:

* Sistemas legados e isolados (falta de integração);
* Dependência de planilhas paralelas e conferências manuais;
* Infraestrutura local (*on-premises*) sujeita a instabilidades e quedas em picos sazonais (como Black Friday e Natal);
* Ausência de uma visão gerencial única em tempo real;
* Equipes com níveis desiguais de letramento e familiaridade digital.

O **elha, aconselha** foi projetado para responder à pergunta *"por onde começar?"*. Através de um questionário objetivo de **8 perguntas estratégicas**, o sistema calcula o **Índice de Maturidade Digital (0 a 100%)**, renderiza um **gráfico radar comparativo** e emite um **Laudo de Boas Práticas priorizado**, viabilizando uma transição gradual e segura (como a implantação de um projeto-piloto).

---

## 🏛 2. Os 4 Pilares de Boas Práticas Aplicados no Diagnóstico

O diagnóstico estrutura-se em quatro dimensões fundamentais da transformação digital:

* **☁️ Infraestrutura e Migração para a Nuvem:** Avalia a elasticidade operacional em picos de demanda e a política de contingência. Recomenda modelos de serviço (**SaaS, PaaS ou IaaS**) adequados ao cenário, rotina automatizada de **backup 3-2-1**, redundância de links e monitoramento financeiro (**FinOps**).
* **🔄 Sistemas Empresariais (ERP/CRM) e Fluxo de Dados:** Analisa o nível de integração entre vendas, estoque e financeiro, além do acompanhamento de KPIs. Recomenda integração via **APIs**, consolidação de uma fonte única da verdade (**Single Source of Truth**) e dashboards em tempo real para eliminar silos de informação.
* **🤖 IA Generativa e Automação No-Code:** Identifica o grau de automatização de rotinas repetitivas e a adoção de inteligência artificial. Sugere fluxos automatizados **No-Code** (integração *marketing → venda → estoque*) e o uso de assistentes de IA sob supervisão humana (**Human-in-the-Loop**).
* **🛡️ Governança, Ética e Segurança Digital (LGPD):** Verifica controles de acesso, conformidade legal, capacitação interna e diretrizes de uso de IA. Recomenda autenticação multifator (**MFA**), princípio do menor privilégio, anonimização de dados, políticas de uso ético de IA e programas contínuos de treinamento.

### ⚙️ Como o Aplicativo Funciona

| Etapa | Descrição |
| :--- | :--- |
| **Entrada** | Identificação da empresa (nome, setor, porte) e resposta a **8 perguntas** (2 por pilar), com escala de 5 opções pontuadas de `0` a `4`. |
| **Cálculo** | **Nota do Pilar:** `(soma ÷ 8) × 100` <br> **Nota Geral:** Média aritmética dos 4 pilares. Processamento 100% em JavaScript client-side, sem recarregamento de página. |
| **Classificação** | `0–29%` Iniciante · `30–59%` Em Transição · `60–84%` Conectada · `85–100%` Líder Digital |
| **Saída** | Cards de desempenho por pilar, gráfico radar dinâmico (`Chart.js`) e laudo técnico priorizado pelos pilares de menor pontuação. |
| **Recursos Extras** | Botão **"Carregar Empresa Exemplo (VarejoAtivo)"** para simulação imediata e botão **"Imprimir / Salvar Laudo em PDF"**. |

### 🔗 Conexão com o Plano de Modernização (A3)

As questões e recomendações do aplicativo foram mapeadas diretamente a partir dos requisitos levantados no diagnóstico da **VarejoAtivo**:
* **R1:** Integração de sistemas corporativos (ERP/CRM/E-commerce);
* **R2:** Visão única do cliente e conformidade com a LGPD;
* **R3:** Migração para nuvem elástica e resiliente;
* **R4:** Dashboards gerenciais e indicadores em tempo real;
* **R5:** Transição gradual (piloto) e capacitação contínua das equipes.

---

## 🛠️ 3. IAs Generativas e Ferramentas Utilizadas

| Ferramenta / IA | Aplicação no Projeto |
| :--- | :--- |
| **Claude (Anthropic)** | Adaptação do prompt mestre ao contexto da VarejoAtivo, definição da matriz de perguntas, pesos, faixas de maturidade e estruturação da documentação. *(Ajustar caso outra IA tenha sido utilizada nesta etapa)* |
| **[PREENCHER: ex. Google AI Studio / Lovable / ChatGPT]** | Geração, prototipação e refinamento do código-fonte (`HTML/CSS/JS`). |
| **TailwindCSS & Chart.js (CDN)** | Estilização executiva responsiva, paleta visual amigável e renderização do gráfico radar de maturidade. |
| **GitHub & GitHub Pages** | Controle de versão distribuído e hospedagem estática em nuvem. |

---

## 🧠 4. Diário de Construção: Como Construímos e Refinamos o App

* **Concepção e Engenharia de Prompt:** Optamos pela **Opção B (Diagnóstico 360º)** por sua aderência direta às frentes do nosso plano A3 (nuvem, ERP/CRM, dados, automação, pessoas e segurança). O prompt inicial atribuiu à IA o papel de engenheiro de software sênior e consultor de negócios, contextualizou o cenário da VarejoAtivo, estabeleceu as 8 perguntas (escala `0` a `4`), definiu as faixas de classificação, restringiu a arquitetura a um arquivo único (`index.html`) e exigiu a diretriz de *Privacy by Design*.
* **Ajustes e Refinamentos Técnicos:** `[PREENCHER com as melhorias aplicadas após os testes iniciais — ex.: diferenciação entre SaaS, PaaS e IaaS no pilar de Nuvem; inclusão das etiquetas de rastreabilidade (R1–R5) no laudo; ajuste de CSS (@media print) para exportação limpa em PDF; validação de campos obrigatórios antes do cálculo.]`
* **Principal Aprendizado:** `[PREENCHER com a síntese do aprendizado da equipe sobre arquitetura em nuvem, integração de sistemas e uso estratégico de IA Generativa.]`

---

## 🔒 Privacy by Design (LGPD)

Todos os dados inseridos no diagnóstico são processados exclusivamente na memória local do navegador (*client-side*). O aplicativo **não transmite, coleta ou armazena** informações empresariais ou pessoais em bancos de dados ou servidores externos.

---

## ▶️ Como Executar Localmente

1. Faça o download do arquivo `index.html` (ou clone este repositório: `git clone https://github.com/EduardoGoncalves-02/Site-Consultoria-Digital-A3.git`).
2. Dê um duplo clique sobre o arquivo `index.html` para abri-lo em qualquer navegador moderno *(requer conexão com a internet para carregar as bibliotecas TailwindCSS e Chart.js via CDN)*.
3. Clique em **"Carregar Empresa Exemplo (VarejoAtivo)"** para visualizar uma simulação completa instantaneamente.
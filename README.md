<div align="center">
  <h1>Hortifruti Cashflow</h1>

  <p>
    Single Page Application (SPA) para gestão financeira, controle diário de fluxo de caixa e geração de relatórios em PDF e Excel voltada a micronegócios de varejo alimentar, construída com <strong>React 19</strong> e <strong>Vite 8</strong>.
  </p>

  <p>
    <a href="https://hortifruti-cashflow.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Demo_ao_Vivo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar Demo ao Vivo" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-8.0-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
    <img src="https://img.shields.io/badge/React_Router-7.16-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router DOM" />
    <img src="https://img.shields.io/badge/Recharts-3.8-22B5BF?style=flat-square" alt="Recharts" />
    <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/CSS3-Responsive-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  </p>
</div>

---

## Sobre o Projeto

Pequenos comércios de varejo alimentar frequentemente operam o fluxo de caixa em anotações manuais, dificultando a conferência de sangrias, entradas, saldo acumulado e fechamento diário. O **Hortifruti Cashflow** digitaliza essa operação em uma aplicação web leve, direta e independente de infraestrutura complexa.

Projetada com foco em usabilidade operacional e baixa carga cognitiva no balcão, a aplicação oferece abertura e fechamento de caixa, painel analítico em tempo real com gráficos comparativos, persistência automática no navegador e exportação instantânea de relatórios formatados em **PDF** e **Excel (`.xlsx`)**.

---

## Funcionalidades Principais

- **Dashboard analítico em tempo real (`/painel`):** indicadores consolidados de saúde financeira e gráficos responsivos de receitas vs. despesas renderizados com `Recharts`.
- **Operação completa de fluxo de caixa (`/fluxo` e `/novo-lancamento`):** abertura de caixa com saldo inicial, lançamento categorizado de entradas e saídas/sangrias, formatação monetária em Real (`R$`) e fechamento consolidado.
- **Filtragem histórica e relatórios (`/relatorios`):** consulta filtrada por tipo e intervalo de datas sobre o histórico de movimentações.
- **Exportação corporativa em PDF (`/impressao`):** geração direta de relatórios prontos para impressão e arquivamento utilizando `html2pdf.js`.
- **Exportação de planilhas Excel estilizadas:** geração client-side de arquivos `.xlsx` com cabeçalhos estruturados, células mescladas e formatação visual via `xlsx-js-style`.

---

## Arquitetura & Decisões Técnicas

- **Estado Global Persistente (`src/context/AppContext.jsx`):** centralização do estado operacional (`hortifruti_caixa`, `hortifruti_historico` e `hortifruti_filtro`) via **React Context API**, com hidratação preguiçosa na inicialização e sincronização reativa no `localStorage` a cada alteração.
- **Roteamento SPA com Layout Compartilhado (`src/App.jsx`):** organização em `React Router DOM v7` separando a tela inicial (`/`) das rotas operacionais aninhadas sob `MainLayout` + `Sidebar` (`/painel`, `/fluxo`, `/novo-lancamento`, `/relatorios` e `/impressao`).
- **Pipeline de Documentos 100% Client-Side:** geração de PDFs e planilhas Excel diretamente no navegador do operador, eliminando latência de rede e custos de servidor para geração de demonstrativos.

---

## Stack Tecnológica

| Camada | Tecnologias / Pacotes (`package.json`) |
| :--- | :--- |
| **Core & Build** | `react` (`^19.2.6`), `react-dom` (`^19.2.6`), `vite` (`^8.0.12`), `@vitejs/plugin-react` |
| **Roteamento & Estado** | `react-router-dom` (`^7.16.0`), React Context API + `localStorage` |
| **Visualização de Dados** | `recharts` (`^3.8.1`) |
| **Exportação de Arquivos** | `html2pdf.js` (`^0.14.0`), `xlsx-js-style` (`^1.2.0`) |
| **Qualidade de Código** | `eslint` (`^10.3.0`), `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` |

---

## Estrutura do Projeto

```text
hortifruti-cashflow/
├── index.html                  # Documento raiz da SPA
├── package.json                # Scripts e dependências do projeto
├── vite.config.js              # Configuração do bundler Vite + plugin React
├── eslint.config.js            # Regras de lint para React 19 e Hooks
└── src/
    ├── main.jsx                # Montagem da árvore React
    ├── App.jsx                 # Provedor global e definição das rotas SPA
    ├── index.css               # Estilos globais e layout responsivo
    ├── context/
    │   └── AppContext.jsx      # Estado global do caixa, histórico, filtros e persistência localStorage
    ├── components/
    │   ├── MainLayout.jsx      # Shell estrutural das telas internas
    │   └── Sidebar.jsx         # Menu lateral de navegação rápida
    └── pages/
        ├── Home.jsx            # Tela de entrada do sistema
        ├── Painel.jsx          # Dashboard com indicadores e gráficos Recharts
        ├── FluxoCaixa.jsx      # Controle de abertura, movimentações e fechamento de caixa
        ├── NovoLancamento.jsx  # Formulário de registro de entradas e saídas
        ├── Relatorios.jsx      # Histórico filtrado e exportação em Excel (.xlsx)
        └── Impressao.jsx       # Layout dedicado para geração de PDF
```

---

## Como Executar Localmente

### Pré-requisitos
- **Node.js** 20+ e **npm**

### Passo a passo

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com/AlessandroMoreira19/hortifruti-cashflow.git
   cd hortifruti-cashflow
   npm install
   ```

2. **Inicie o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```

3. **Scripts adicionais disponíveis no `package.json`:**
   - `npm run build` — gera o bundle otimizado de produção em `dist/`
   - `npm run preview` — serve localmente o build de produção
   - `npm run lint` — executa a verificação estática com ESLint

---

## Autor

Desenvolvido por **Alessandro Moreira**

- **Demo ao Vivo:** [hortifruti-cashflow.vercel.app](https://hortifruti-cashflow.vercel.app)
- **Portfólio:** [alessandromoreira19.vercel.app](https://alessandromoreira19.vercel.app)
- **Página do Projeto:** [alessandromoreira19.vercel.app/projetos/hortifruti-cashflow](https://alessandromoreira19.vercel.app/projetos/hortifruti-cashflow)
- **GitHub:** [@AlessandroMoreira19](https://github.com/AlessandroMoreira19)

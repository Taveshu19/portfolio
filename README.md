# Gustavo Oliveira — Portfólio de automação e IA

Sou formado em Análise e Desenvolvimento de Sistemas e trabalho com dados e automação desde 2024. Hoje meu trabalho é pegar processos que dependem de gente digitando e conferindo coisa à mão e transformar em sistema, usando IA onde ela realmente ajuda.

Aqui estão os projetos que construí. A maior parte foi feita para a empresa onde trabalho e lida com notas fiscais. Em cada caso, mostro o problema, como resolvi, as decisões que tomei e o que deu errado no caminho.

- **Código público para consulta:** [Plataforma de Notas Fiscais](https://github.com/Taveshu19/plataforma-notas-fiscais), com nomes e dados fictícios, 15 documentos técnicos e [demonstração ao vivo](https://taveshu19.github.io/plataforma-notas-fiscais/).
- **Site interativo:** [https://taveshu19.github.io/portfolio-ia/](https://taveshu19.github.io/portfolio-ia/): cada projeto abre num painel, com demonstrações ao vivo e experimentos 3D. Código em [portfolio-ia](https://github.com/Taveshu19/portfolio-ia).
- **Código aberto:** [Plataforma de Medição](https://github.com/Taveshu19/plataforma-medicao), um projeto pessoal, protótipo concluído e em pausa.

📫 gustavossouza0109@gmail.com · [LinkedIn](https://www.linkedin.com/in/gustavo-oliveira-5b0a28321/)

## Projetos

Para começar: veja a **leitura de documentos com IA** e o **assistente de consultas** para conhecer minhas implementações com modelos de linguagem. A **plataforma de notas fiscais** mostra a automação completa em produção. Para avaliar o código, explore a **Plataforma de Notas Fiscais** e a **Plataforma de Medição de Empreiteiros**.

**[Plataforma de notas fiscais](casos/01-plataforma-notas-fiscais.md)**
O sistema que leva a nota do e-mail do fornecedor até a escrituração. Está em produção desde julho de 2026 e é usado todo dia pela equipe de contas a pagar, em três áreas da empresa. Em novembro, ganhou aprovação em etapas própria, contratos e compras. [Código, documentação e demonstração](https://github.com/Taveshu19/plataforma-notas-fiscais).

**[Leitura de notas com IA](casos/02-leitura-de-documentos-com-llm.md)**
Como coloquei o Gemini para ler os PDFs e, principalmente, como o sistema confere se ele leu certo.

**[Um assistente que consulta o banco](casos/03-assistente-de-ia-com-acesso-ao-banco.md)**
O Claude dentro do painel, respondendo as dúvidas da equipe sobre as notas, sem poder alterar nada sozinho.

**[Integração com o ERP TOTVS Datasul](casos/04-integracao-com-erp.md)**
Gerar o pedido de compra a partir da nota aprovada. Funciona em teste e está em piloto.

**[Como eu desenvolvo](casos/05-desenvolvimento-com-agentes.md)**
Vários agentes de IA trabalhando em paralelo pelo terminal, e como eu organizo isso.

**[Plataforma de Medição de Empreiteiros](casos/06-plataforma-de-medicao.md)**
Projeto pessoal em Next.js e Supabase, com código aberto e testes.

## Laboratório de projetos 3D com IA

Experimentos que rodam no navegador, cada um refeito do zero a partir de uma ideia vista em vídeo (a fonte fica citada) e pensado para um uso prático. Abertos [no site](https://taveshu19.github.io/portfolio-ia/#/obra-3d).

- **[Avanço de obra em 3D](https://taveshu19.github.io/portfolio-ia/#/obra-3d):** a obra cresce conforme o percentual executado de cada pavimento.
- **[Contas a pagar em 3D](https://taveshu19.github.io/portfolio-ia/#/contas-3d):** colunas por fornecedor e mês, coloridas por status, com filtro.
- **[Esteira 3D de notas fiscais](https://taveshu19.github.io/portfolio-ia/#/esteira-notas):** o caminho da nota do e-mail à escrituração, com desvio para revisão humana.
- **[Armazém 3D](https://taveshu19.github.io/portfolio-ia/#/armazem-3d):** gêmeo digital de estoque, com busca e simulação de entrada.
- **[Assistente 3D que fala](https://taveshu19.github.io/portfolio-ia/#/avatar-assistente):** avatar com voz que responde sobre os projetos.
- **[Globo de entregas](https://taveshu19.github.io/portfolio-ia/#/globo-entregas):** rotas e volume por cidade num globo.
- **[Partículas controladas pela mão](https://taveshu19.github.io/portfolio-ia/#/particulas-mao):** interface sem toque com MediaPipe.
- **[Nave Estelar](https://taveshu19.github.io/portfolio-ia/#/nave-estelar):** jogo 3D completo em um arquivo.
- **[Galáxia Sonora](https://taveshu19.github.io/portfolio-ia/#/galaxia-sonora):** shader com música sintetizada em código.

## Projetos que posso desenvolver

- Leitura e validação de documentos com IA, com revisão de exceções.
- Integrações entre APIs, planilhas, e-mail e sistemas de gestão.
- Automações de processos administrativos e financeiros.
- Assistentes de consulta a dados e aplicações web para fluxos de aprovação.

Para conversar sobre um projeto: [LinkedIn](https://www.linkedin.com/in/gustavo-oliveira-5b0a28321/) ou [e-mail](mailto:gustavossouza0109@gmail.com).

## Tecnologias

IA: Claude, Gemini e GPT em produção, function calling, saída estruturada, MCP, Claude Code, Codex, Antigravity, OpenCode e Hermes.
Banco e backend: PostgreSQL e Supabase, SQL Server, MySQL, Python, TypeScript.
Integração: Power Automate, SharePoint, Monday.com, TOTVS Datasul, GitHub Actions.
Front: Next.js, React, Tailwind, HTML, CSS e JavaScript; 3D no navegador com Three.js, WebGL e GLSL; MediaPipe.
Dados: Power BI, Excel, Apache Hop.

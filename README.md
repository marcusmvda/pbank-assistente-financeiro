# Assistente Financeiro Inteligente

Projeto desenvolvido com o objetivo de explorar a aplicação da inteligência artificial no mercado financeiro, utilizando engenharia de prompts, desenvolvimento assistido por IA, Open Finance e Model Context Protocol (MCP).

**Aplicação publicada:** https://pbankpulse.lovable.app/

## 1. Proposta da solução e origem dos dados

O projeto consiste em um assistente financeiro conversacional que busca facilitar a interpretação de informações financeiras por meio de uma interface intuitiva e acessível.

O público-alvo é composto por usuários que desejam compreender melhor suas movimentações financeiras e seus hábitos de consumo.

O assistente foi disponibilizado em uma aplicação web, acessível diretamente pelo navegador, permitindo que o usuário interaja em linguagem natural.

O canal em que o cliente já está presente é [informar o canal identificado na proposta original].

### O que o assistente responde

- Consultas sobre informações financeiras;
- Análise de gastos e hábitos de consumo;
- Interpretação de movimentações financeiras;
- 

### Origem dos dados

- **Modo Demonstração:** Os dados são gerados localmente e de forma determinística por um simulador sintético (`src/lib/pulse-demo.ts`). Contém 31 transações realistas distribuídas nos últimos 65 dias, saldo de R$ 4.812,57 e 4 posições de investimento. Não realiza requisições de rede externas.
- **Modo Pluggy (Dados Reais):**
  - Os dados vêm diretamente dos servidores da **Pluggy** (`https://api.pluggy.ai`), através de rotas de backend protegidas (`src/lib/pluggy.server.ts` e `src/lib/pluggy.functions.ts`).
  - **Endpoints consultados:**
    - `POST /auth`: Geração de API Key temporária de servidor via `PLUGGY_CLIENT_ID` e `PLUGGY_CLIENT_SECRET`.
    - `GET /items/{id}`: Consulta do estado da conexão e data de sincronização do banco.
    - `GET /accounts?itemId={id}`: Saldo, moeda e dados da conta corrente associada.
    - `GET /v2/transactions`: Extrato dos últimos 90 dias com paginação automatizada via cursor (`after`).
    - `GET /investments?itemId={id}`: Posições de investimentos retornadas pela instituição financeira.
  - **Privacidade e Isolamento:** Credenciais da API, tokens de acesso e respostas brutas da Pluggy nunca trafegam para o navegador. A função do servidor valida a sessão do usuário e só autoriza a leitura se o ID do usuário autenticado for idêntico ao `PULSE_OWNER_USER_ID` definido nos segredos do ambiente. Os dados financeiros vivem apenas no estado em memória da tela durante a sessão ativa, sem persistência em banco de dados ou histórico de chat.

O projeto possui caráter demonstrativo e não deve ser interpretado como uma integração bancária em produção.

## 2. Configuração dos servidores MCP

### Pluggy

A Pluggy disponibiliza um servidor MCP remoto que permite consultar sua documentação técnica e compreender conceitos e recursos relacionados ao Open Finance.

Para configurar:

1. Acessar as configurações de MCP do cliente de inteligência artificial.
2. Adicionar um novo servidor.
3. Definir o nome como Pluggy.
4. Selecionar o transporte Streamable HTTP.
5. Inserir a URL: `https://mcp.pluggy.ai/mcp`.
6. Salvar a configuração, sem necessidade de chave de API para consultar a documentação pública.
7. Testar a conexão solicitando uma explicação sobre o conceito de Item, acompanhada das fontes.

Documentação oficial: https://docs.pluggy.ai/pt/docs/developer-tools/mcp

## 3. Especificação e desenvolvimento no Lovable

A aplicação foi desenvolvida no Lovable a partir de uma especificação estruturada, utilizando engenharia de prompts para orientar a construção da interface e das funcionalidades do assistente financeiro que reuniu três especificações integradas:

proposal.md: Definição do objetivo (consultar saldo, gastos, transações e investimentos em uma interface de chat para um Item existente da Pluggy), sob um orçamento estrito de execução.

specs/pulse-bank-chat/spec.md: Requisitos funcionais:

Chat responsivo com atalhos de navegação.
Modo Demonstração (dados fictícios prontos) e Modo Pluggy (acesso restrito ao operador).

Cálculos monetários exatos por magnitude em centavos, sem conversão artificial entre moedas diferentes e mantendo lançamentos PENDING separados de POSTED.

Paginação segura de transações até 90 dias via cursor e tratamento de inconsistências ou instabilidades de rede.

design.md & tasks.md: Identidade visual sóbria (tons de cinza claro, cartões brancos, tipografia azul-marinho e acento verde-petróleo/teal), regras de segurança e testes unitários.

### Ajustes posteriores

Após a construção inicial do MVP, foram realizados os seguintes ajustes:

Conector MCP da Pluggy no Workspace: Adicionado o servidor oficial https://mcp.pluggy.ai/mcp nas ferramentas do projeto para suporte ao desenvolvedor.

Correção de Colisão em Regex de Intenções: A busca inicial por "investimentos" usava correspondência frouxa para a palavra acoes, o que fazia com que palavras terminadas em "ações" (como "transações") fossem classificadas erroneamente. A expressão foi refatorada para \bacoes\b com suite de testes automatizada para garantir a separação.

Narrowing e Tipagem em TypeScript: Ajuste na tipagem discriminada dos cartões de resposta em AnswerCard.tsx para garantir compilação estrita em filtros de períodos.

Simplificação do Cadastro de Usuários (Auto-confirm Email): A configuração de autenticação do backend exigia verificação de e-mail por padrão. Foi atualizada para auto_confirm_email: true, permitindo cadastro e acesso imediato com e-mail e senha sem necessidade de validação externa.

Configuração do Operador do Servidor (PULSE_OWNER_USER_ID): Registro seguro do UUID do usuário autorizado nos segredos do servidor para liberar a ponte com a API real da Pluggy sob isolamento de segurança.

## 5. Evidências de funcionamento

As imagens abaixo demonstram o funcionamento do assistente financeiro, incluindo consultas de saldos, análise de gastos e interpretação de informações financeiras.

Todos os valores apresentados são fictícios e utilizados exclusivamente para fins de demonstração e validação do MVP. Nenhum dado bancário real foi exposto.

<img width="783" height="415" alt="Captura de tela 2026-12-02 115052" src="https://github.com/user-attachments/assets/3a1fe221-914c-442e-bbb1-3a2de0ee8bb9" />

<img width="793" height="635" alt="Captura de tela 2026-12-02 115123" src="https://github.com/user-attachments/assets/02ae89ee-6096-491f-a6c5-54b000b3f59f" />

<img width="632" height="643" alt="Captura de tela 2026-12-02 115228" src="https://github.com/user-attachments/assets/81609dd6-2c26-4a21-91bf-8ab8a2639029" />

---

Projeto desenvolvido para fins educacionais e de portfólio, explorando inteligência artificial aplicada a soluções financeiras, engenharia de prompts e desenvolvimento de aplicações web.

<div align="center">

<img src="../public/logo.svg" alt="DinDin Logo" height="64" style="margin-bottom: 8px;" />

# DinDin
### Central de Planejamento e Controle Financeiro de Alta Performance

[![Status](https://img.shields.io/badge/status-beta-orange?style=for-the-badge&logo=statuspage&logoColor=white)](https://github.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://supabase.com)

</div>

O **DinDin** é um planejador financeiro pessoal que nasceu de uma necessidade real do desenvolvedor: a busca por uma ferramenta que proporcionasse organização rigorosa, simplicidade visual e controle tático ativo sobre o dinheiro, livre das distrações de planilhas complexas ou aplicativos genéricos.

Para assegurar **privacidade absoluta e controle total de dados**, a plataforma foi projetada sob o princípio da segurança por design, o que significa que o sistema **não possui qualquer tipo de conexão, integração ou vínculo automatizado com contas ou APIs de instituições bancárias**.

O propósito do DinDin é ser um livro-caixa inteligente e interativo de alta usabilidade, focado no registro ativo de suas movimentações passadas e no agendamento de seus compromissos futuros. A partir desses dados inseridos de forma controlada por você, a plataforma gera relatórios analíticos dinâmicos, gráficos de consumo e projeções temporais de fluxo de caixa para guiar o seu planejamento financeiro de forma ativa, segura e altamente previsível.


---

> [!WARNING]
> **Este projeto é proprietário (Código Privado) e está em fase ativa de desenvolvimento (Versão Beta).**
> Funcionalidades estão sendo iteradas continuamente. Oscilações de comportamento ou indisponibilidades pontuais podem ocorrer no ambiente de demonstração.
>
> Encontrou um bug ou tem uma sugestão de usabilidade? Seu feedback é parte essencial do desenvolvimento.
> **[→ Abrir o Formulário de Feedback e Sugestões](https://docs.google.com/forms/d/e/1FAIpQLSfaRdefJx-2gDnsIzGJre2KArNhH1x2Cnce2aj3rX_PDFfxvA/viewform?usp=dialog)**

---

## O Problema

A maioria dos gerenciadores financeiros pessoais falha ao tentar equilibrar usabilidade e precisão técnica, apresentando os seguintes pontos de atrito:

*   **Inserção manual cansativa:** Exigência de digitação manual de cada transação de forma isolada, ignorando a existência de extratos bancários digitais.
*   **Projeção de caixa incompleta:** Gastos parcelados de cartão de crédito e faturas futuras raramente aparecem na visão de planejamento junto com as contas a pagar padrão.
*   **Mistura de regimes contábeis:** O histórico de transações que já aconteceram e as estimativas futuras convivem na mesma linha do tempo sem distinção visual, gerando ruído e decisões equivocadas.
*   **Visual poluído e cansativo:** Interfaces datadas com excesso de cores berrantes que geram fadiga de uso durante revisões financeiras prolongadas.

---

## A Solução

O **DinDin** é uma central de comando financeiro que unifica o histórico de liquidações ao planejamento tático de despesas futuras em uma única interface:

*   **Regime de Caixa (Passado):** O extrato do que já foi realizado — transações conciliadas, faturas pagas e comprovantes anexados.
*   **Regime de Competência (Futuro):** O mapa do fluxo de caixa projetado — parcelas de faturamento, faturas abertas de cartões, despesas recorrentes e previsões diárias de saldo.

A separação de visualização é técnica e automatizada. O usuário consome o que importa para cada contexto de forma limpa e sem filtros complexos.

---

## Funcionalidades de Destaque

### 🔬 Importador OFX
Upload de extratos bancários nos formatos **OFX** e **CSV** com interface de mapeamento visual interativo:
*   Mapeamento de colunas arrastável (Click-to-Map) com detecção automática de cabeçalhos.
*   Confronto inteligente de dados para identificar e impedir a importação de transações duplicadas (reconciliação passiva).
*   Mecanismo de auto-fill que propaga classificações e categorias de lançamentos anteriores para itens idênticos de forma automática.

### 💳 Cartões de Crédito
Controle dinâmico de limites de crédito e faturas integradas por banco:
*   Visualização de cartões em formato de carteira com controle de limite disponível atualizado em tempo real a cada compra ou estorno.
*   Visualização detalhada de faturas por competência: abas de faturas **abertas**, **fechadas**, **vencidas** e **futuras**.
*   **Conciliação em Lote:** O pagamento de uma fatura gera uma Transação Mestre única no extrato bancário, liquida em lote todas as compras filhas do período no banco de dados e restabelece o limite do cartão instantaneamente.

### 📅 Fluxo de Caixa
Linha do tempo diária organizada de forma cronológica com indicadores de saúde financeira:
*   Visualização da **evolução do saldo futuro** dia a dia com base em receitas e despesas previstas (PENDING).
*   Status de vencimento dinâmicos e coloridos (`Vencido`, `Hoje`, `Em breve`, `Agendado`) calculados de forma ultra-rápida em memória.
*   Sinalização de urgência com ícones e backgrounds circulares semânticos de alta legibilidade na extrema esquerda das linhas.

### 📊 Business Intelligence & Relatórios
Central de inteligência analítica que traduz a massa de dados do banco em gráficos interativos e demonstrativos de exportação local:
- **Raio-X de Categorias:** Gráfico de Donut que agrupa de forma automática as 5 maiores fontes de despesa e consolida as menores sob o marcador neutro "Outros", mantendo a legibilidade e evitando sobrecarga visual.
- **Gráfico de Barras de Fornecedores:** Classificação horizontal que expõe de forma instantânea quais são os principais ralos e canais de escoamento financeiro do mês.
- **Exportação de Relatórios PDF:** Geração local e instantânea de documentos de auditoria e extratos formatados (com suporte a modelos de Extrato Detalhado ou Resumo Gerencial).

---

### 🧪 Simulações de Cenários
Um ambiente de sandbox financeiro projetado para prever o impacto de decisões financeiras complexas antes de tomá-las no mundo real:
- **Criação de Eventos Hipotéticos:** Inserção de receitas ou despesas simuladas (à vista ou parceladas) para rascunhar cenários como a compra de um veículo ou um aumento salarial estimado.
- **Projeção de Impacto de 12 Meses:** Tabela de balanço e gráfico de tendência que demonstram como o saldo final se comportará em relação ao saldo real do usuário mês a mês, calculando a diferença (Delta) de forma reativa.
- **Segurança de Dados (Isolamento):** Todo o processamento de simulação ocorre em uma camada isolada na memória, garantindo que nenhum teste ou rascunho de cenário altere o livro-caixa real das transações do usuário.

---

## Diferenciais de Engenharia

### Sincronização Temporizada de Preferências (Debounce)
Para evitar que o banco de dados (Supabase) sofra sobrecarga de requisições de rede enquanto o usuário alterna rapidamente entre cores e temas nas configurações, o sistema aplica o padrão **Local-First com Debounce de 1.5 segundos**. A interface muda de cor instantaneamente (0ms de feedback visual), mas o salvamento de persistência em nuvem só é enviado ao banco após o usuário cessar os cliques por 1.5s, reduzindo em até 90% as chamadas de API.

### Ledger Contábil e Triggers de Banco de Dados
A integridade matemática do limite de cartões de crédito e o cascateamento reverso de deleções de faturas são implementados como **triggers transacionais em PL/pgSQL diretamente no banco de dados**, e não no cliente. Isso garante que, mesmo diante de instabilidades de rede no navegador, o banco de dados nunca caia em estados de inconsistência ou duplicação.

### Evitando o Anti-padrão de Layout Shifts (Flickering)
O carregamento da SPA utiliza uma **Guarda de Tempo Limite (Timeout Guard)** de 2.5 segundos na inicialização. Caso a rede oscile, o sistema aborta a espera ativa de rede, carrega as preferências salvas no `localStorage` de forma síncrona e destrava a tela de carregamento, garantindo que o usuário nunca fique preso em loaders infinitos e eliminando piscadas de estilos.

### Segurança e Isolamento Multilocatário (Tenant Isolation)
Toda a infraestrutura de arquivos e anexos de comprovantes no Supabase Storage utiliza **políticas RLS de isolamento de pastas baseadas no ID do usuário**. Um Usuário A é criptograficamente impossibilitado de listar ou ler arquivos de um Usuário B na borda do servidor, e os nomes dos arquivos são substituídos por UUIDs randômicos para neutralizar ataques de injeção de caminho (Path Traversal).

---

## Stack Tecnológica

*   **Frontend:** React 18 + TypeScript 5
*   **Estilização:** Tailwind CSS 3 (Dynamic Variables + Dark Mode custom selectors)
*   **Dev Server & Bundler:** Vite 5
*   **Banco de Dados & Serverless:** PostgreSQL via Supabase (RLS Policies, Triggers e RPCs)
*   **Mapeamento de Cores:** Canal Alfa dinâmico (RGB custom parameters)
*   **Gráficos:** Recharts (grades de contraste adaptativo integradas via CSS)
*   **Animações:** Framer Motion (transições `ease-out-expo` de 300ms)
*   **Geração de PDF:** jsPDF (estrutura de relatórios gerenciais)
*   **Segurança de Sessão:** Desmontagem Chaveada do React (`key={userId}`) no logout

---

<div align="center">

Feito com foco em integridade contábil, segurança da informação e performance de interface.

</div>
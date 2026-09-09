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

*   **Inserção manual cansativa:** Exigência de digitação manual de cada transação de forma isolada, ignorando a existência de extratos bancários digitais e compras em lote.
*   **Projeção de caixa incompleta:** Gastos parcelados de cartão de crédito e faturas futuras raramente aparecem na visão de planejamento junto com as contas a pagar padrão.
*   **Mistura de regimes contábeis:** O histórico de transações que já aconteceram e as estimativas futuras convivem na mesma linha do tempo sem distinção visual, gerando ruído e decisões equivocadas.
*   **Parcelamentos falsos para contas fixas:** Falta de suporte nativo a salários, aluguéis e contas de consumo variáveis (água e luz), forçando o usuário a simular parcelamentos artificiais de 60x.
*   **Visual poluído e cansativo:** Interfaces datadas com excesso de cores berrantes que geram fadiga de uso durante revisões financeiras prolongadas.

---

## A Solução

O **DinDin** é uma central de comando financeiro que unifica o histórico de liquidações ao planejamento tático de despesas futuras em uma única interface:

*   **Regime de Caixa (Passado):** O extrato do que já foi realizado — transações conciliadas, faturas pagas, recibos auditados e comprovantes anexados.
*   **Regime de Competência (Futuro):** O mapa do fluxo de caixa projetado — parcelas de faturamento, faturas abertas de cartões, contratos recorrentes automatizados e previsões diárias de saldo com média móvel.

A separação de visualização é técnica e automatizada. O usuário consome o que importa para cada contexto de forma limpa, rápida e sem filtros complexos.

---

## Funcionalidades de Destaque

### 🔬 Importador OFX & CSV
Upload de extratos bancários com interface de mapeamento visual interativo:
*   Mapeamento de colunas arrastável (Click-to-Map) com detecção automática de cabeçalhos e separadores.
*   Confronto inteligente de dados para identificar e impedir a importação de transações duplicadas (reconciliação passiva).
*   Mecanismo de auto-fill que propaga classificações e categorias de lançamentos anteriores para itens idênticos de forma automática.

### 👨‍👩‍👧‍👦 DinDin Família — Finanças Compartilhadas
Arquitetura multi-tenant desenhada para a gestão orçamentária conjunta de lares e casais sem comprometer a privacidade individual:
*   **Alternância de Espaços (Workspace Switcher):** Transição com 1 clique entre o *Espaço Pessoal (100% Privado)* e o *Espaço Familiar (Compartilhado)* no topo da barra lateral ou cabeçalho fixo, mantendo isolamento estrito de dados contábeis.
*   **Modelo de Visibilidade Hierárquica Piramidal (RBAC):**
    *   **Proprietário (Dono):** Acesso à consolidação patrimonial completa e auditoria das movimentações de todos os integrantes da casa.
    *   **Administrador:** Acompanhamento de membros e dependentes.
    *   **Modo Casal / Visão Total:** O Dono pode conceder permissão de visualização financeira total para um Administrador específico, permitindo que ambos os cônjuges visualizem o saldo consolidado, extratos e cartões da casa com transparência mútua.
    *   **Membro & Dependente:** Registram seus próprios gastos e acompanham o orçamento da casa ou visualizam mesadas de forma direcionada.
*   **Acesso Estritamente de Leitura para Superiores:** Donos e Administradores possuem poder de auditoria e consolidação, mas não podem alterar, editar ou liquidar lançamentos criados por outros membros.
*   **Central de Governança Familiar:** Página dedicada com código de convite amigável (`FAM-XXXXXX`), feed de atividades dos últimos 7 dias com paginação, relatórios de divisão de despesas nativos na página e modal de configurações com trava de segurança para exclusão.

### 💳 Cartões de Crédito & Débito e Faturas
Central panorâmica de inteligência de crédito e controle prático de faturas:
*   **Divisão 60/40 no Desktop:** O lado esquerdo (60%) abriga a visão estratégica de longo prazo, enquanto o lado direito (40%) preserva o extrato mensal de compras e o fluxo de pagamento com modal de ajuste de valor.
*   **Curva das Próximas Faturas (12 Meses):** Gráfico de linhas contínuo (Recharts Spline) com **sincronização bidirecional por clique**: clicar sobre qualquer ponto de mês no gráfico da esquerda carrega instantaneamente a fatura daquele período na coluna da direita.
*   **Alternador de Visão (Futuro vs. Histórico):** Alterne entre a projeção de faturas futuras e a evolução de faturas já pagas com indicador de crescimento percentual mês a mês (MoM Delta).
*   **Termômetro de Limites e KPIs:** Acompanhe o limite total, o volume comprometido com parcelamentos futuros e o limite realmente livre hoje, além da média mensal de faturas e ticket médio por compra.
*   **Raio-X de Categorias e Estabelecimentos:** Descubra onde o limite do cartão é mais consumido, com barras proporcionais e modais dedicados de visualização completa ("Ver todas").
*   **Módulo Dedicado para Cartão de Débito:** Exclusivo de débito com saldo da conta bancária vinculada em tempo real, gráfico histórico de 12 meses, ticket médio e botão de atalho `+ Nova Compra no Débito` pré-configurado.

### 📝 Lançamento Rápido em Lote na Fatura
Ambiente de digitação contínua de alta velocidade para compras de cartão de crédito:
*   **Digitação em Estilo Planilha:** Lance dezenas de comprovantes sem fechar o modal, com navegação por teclado (`Enter` avança colunas e `Ctrl + Enter` cria novas linhas).
*   **Totalizador Vivo no Topo:** O cabeçalho recalcula o valor consolidado da fatura em tempo real conforme os valores são digitados na grade, acompanhado de popover de consulta de itens já salvos.
*   **Cálculo Flexível por Linha (Total vs. Parcela):** Escolha individualmente em cada linha se o valor digitado representa o *Valor Total da Compra* ou o *Valor Mensal da Parcela*, com suporte a parcelamentos livres de 1 a 60x com sufixo estático (`À vista` ou `x`).
*   **Cascateamento de Parcelas em Competências Futuras:** O sistema divide os centavos com exatidão matemática na primeira parcela, agenda as parcelas futuras nos meses correspondentes com o vencimento do cartão e atualiza o limite disponível no Supabase atomicamente.
*   **Sub-Painel Expansível de Detalhes:** Painel sanfonado por linha para adicionar descrição complementar, etiquetas (#tags), observações e anexar comprovantes (imagens/PDFs com compressão no cliente).
*   **Autocomplete e Auto-Fill:** Busca rápida por digitação de lojas e categorias com criação de novos itens em tempo real e auto-preenchimento de categorias frequentes.

### 🔁 Gestão de Contratos Recorrentes & Contas de Consumo
Eliminação definitiva de parcelamentos artificiais para despesas e receitas contínuas:
*   **Cockpit Central no Caixa:** Gerencie salários, aluguéis, condomínios e mensalidades em um modal dedicado acessível diretamente pela barra de ferramentas do Fluxo de Caixa.
*   **Média Móvel Inteligente (Luz, Água, Gás):** Estimativa automática baseada nas últimas contas reais pagas, auto-recalibrando as projeções dos meses futuros a cada novo pagamento registrado, com trava de desconsideração para picos anômalos (outliers / vazamentos).
*   **Janela Rolante de 6 Meses:** O banco de dados garante 6 meses contínuos de visibilidade futura no Caixa, empurrando novos meses para o final da fila de forma autônoma conforme o tempo passa.
*   **Toggle de Consumo na Toolbar do Caixa:** Botão `[ ⚡ Consumo ]` na barra de ferramentas que permite incluir ou desconsiderar as estimativas de água/luz do cálculo do Saldo Previsto com 1 clique.
*   **Imutabilidade Contábil:** Excluir ou pausar contratos remove estritamente apenas projeções pendentes futuras, mantendo 100% do histórico de pagamentos passados protegido.

### 🏦 Simulador Institucional de Empréstimos & Financiamentos
Ambiente de engenharia financeira avançada integrado à página de Simulações:
*   **Tabelas Price e SAC com CET:** Simule empréstimos pessoais, consignados, CDC de veículos e financiamentos imobiliários com juros compostos exatos, conversão automática de taxas (% a.m. $\leftrightarrow$ % a.a.) e comparativo de economia de juros SAC vs. Price.
*   **Cronograma Completo e Projeção no Saldo:** Tabela detalhada mês a mês de parcelas, juros, amortização e saldo devedor restante, acompanhada do gráfico e tabela de Projeção de Impacto no Saldo Futuro do seu Caixa (Saldo Base vs. Simulado vs. Delta).
*   **Ação "Tornar Realidade":** Converta a simulação aprovada em lançamentos reais com 1 clique, gerando o aporte de receita na conta e agendando as parcelas futuras na timeline.

### ⚡ Baixa de Lançamentos em Lote no Caixa
Liquidação rápida de múltiplos compromissos em uma única operação:
*   **Seleção por Morphing Checkbox:** O círculo de status da esquerda na linha do Caixa transforma-se suavemente em um checkbox quadrado cinza no hover, permitindo selecionar múltiplas contas sem poluição visual estática.
*   **Barra Flutuante de Totais no Rodapé:** Visualização da contagem e somatório líquido ao vivo de entradas e saídas selecionadas, ativada para lotes de $\ge 2$ itens.
*   **Modal de Efetivação em Acordeão Exclusivo:** Centralizador de baixa rápida com totalizador no topo, preenchedor global de mesma data e sanfonas individuais para customizar contas bancárias e dados de cada lançamento.

### ⚡ "Salvar e Novo" com Fixação de Campos (Pins)
Digitação contínua e rápida de novos lançamentos manuais:
*   Botão `Salvar e Novo` no rodapé do formulário que salva o registro atual e reseta os campos sem fechar o modal, com foco automático imediato no primeiro campo.
*   Mini-ícones de tachinha (`Pin`) nos rótulos de *Data*, *Conta/Banco* e *Categoria* que permitem travar seletivamente quais valores serão mantidos no formulário seguinte.

### 📅 Cronograma de Parcelas & Gestão de Escopo
Controle visual e governança contábil na criação e edição de compras parceladas:
*   **Resumo do Compromisso:** Visualização do horizonte completo de impacto no orçamento (`Mês Inicial → Mês Final`), valor total do bem e parcela mensal antes da gravação definitiva.
*   **Grade de Cápsulas de Vencimentos:** Calendário compacto em pílulas (`1/10`, `2/10`...) que expõe o cronograma de vencimentos de forma limpa, eliminando tabelas repetitivas.
*   **Seletor Triplo de Escopo na Edição:** Escolha precisa de aplicação ao editar qualquer parcela da série (`Apenas esta parcela`, `Desta em diante` ou `Todas as pendentes`), com destaque visual dinâmico dos meses afetados e proteção contábil rígida que impede a alteração retroativa de parcelas já efetivadas no passado.

### 📅 Fluxo de Caixa Temporal & Previsibilidade
Linha do tempo diária organizada de forma cronológica com indicadores de saúde financeira:
*   Visualização da **evolução do saldo futuro** dia a dia com base em receitas e despesas previstas (PENDING).
*   Status de vencimento dinâmicos e coloridos (`Vencido`, `Hoje`, `Em breve`, `Agendado`) calculados de forma ultra-rápida em memória.
*   Sinalização de urgência com ícones e backgrounds circulares semânticos de alta legibilidade na extrema esquerda das linhas.

### 📊 Business Intelligence & Relatórios Analíticos
Central de inteligência analítica organizada em 3 abas temáticas (`Visão Geral`, `Hábitos & Custos`, `Previsões & Assinaturas`):
*   **Ritmo Diário de Caixa:** Gráfico de linhas e áreas suaves que expõe a topografia contínua de oscilação entre curvas de receitas e despesas diárias ao longo do mês, com linha de média e picos.
*   **Matriz de Custos (Fixos vs. Variáveis):** Separação contábil entre despesas essenciais/dívidas inegociáveis e gastos discricionários que podem ser cortados, com diagnóstico de flexibilidade financeira.
*   **Comprometimento de Renda Futura (12 Meses):** Projeção visual dos próximos 12 meses que expõe o quanto da sua renda futura já está comprometida com parcelas de cartão de crédito pendentes.
*   **Auditoria de Assinaturas & Recorrências:** Rastreamento automatizado de serviços mensais contínuos com cálculo de impacto e dreno anualizado projetado.
*   **Raio-X de Eventos por Etiquetas (#Tags):** Análise transversal de gastos por projetos ou acontecimentos específicos com gaveta lateral de auditoria detalhada.
*   **Deltas Comparativos (MoM / YoY):** Indicadores percentuais de crescimento ou redução de despesas e receitas em relação ao período anterior nos cards KPI e listas.
*   **Popovers:** Micro-ícones de ajuda `(i)` ao lado dos títulos dos relatórios explicando o que o gráfico analisa, quais critérios foram usados e dicas práticas de gestão.
*   **Exportação de Relatórios PDF:** Geração local e instantânea de documentos de auditoria e extratos formatados (modelos Detalhado ou Gerencial).

### ✨ DinDin Copilot — Inteligência Artificial Financeira
Assistente inteligente e consultor financeiro integrado à plataforma:
*   **Arquitetura Serverless Blindada:** Consultas processadas de forma segura na borda da nuvem via Supabase Edge Functions (Deno) com Google Gemini 1.5 Flash, mantendo as chaves de API 100% protegidas contra inspeções no navegador.
*   **Controle de Cotas no Banco:** Sistema de rate limiting transacional no PostgreSQL que garante 10 consultas por dia por usuário com reset automático à meia-noite e contador visível na UI.
*   **Gaveta Lateral Global (`Ctrl + J`):** O Copilot pode ser consultado em qualquer tela do sistema sem sair da visualização ativa, com sugestões rápidas persistentes com navegação por setas e respostas completas sem cortes.
*   **Consultor e Manual do Sistema:** A IA está calibrada para responder diagnósticos analíticos sobre a saúde financeira do usuário e também tirar dúvidas práticas sobre o funcionamento de todas as ferramentas do DinDin.

### 🎨 Motor de Temas, Design System & Modo Discrição
Personalização visual completa da interface para se adequar ao ambiente do usuário:
*   **Estilo Claro:** Superfícies translúcidas de alta definição com cores primárias sólidas (Indigo, Blue, Emerald, Rose) de nível 600, garantindo alto contraste contra o branco.
*   **Estilo Escuro:** Grafite profundo neutro com cartões em cinza escuro translúcido, bordas finas e **sobrescrita de brilho de contraste** (as cores primárias mudam automaticamente para tons pastéis luminosos nível 400, garantindo excelente leitura sem cansaço ocular).
*   **Modo Discrição (Privacy Mode):** Ocultação instantânea de todos os saldos e valores monetários por asteriscos (`R$ ***`), revelando o valor real de forma fluida apenas ao passar o mouse por cima do elemento via`.
*   **Mini-Headers Fixos (Sticky Headers):** Cabeçalhos compactos com Glassmorphism que deslizam suavemente após 105px de rolagem em todas as páginas, sincronizados com a Sidebar flutuante autocolapsável (Hover-to-Expand).
*   **Cadastro Interativo (Onboarding em 4 Etapas):** Rampa de entrada minimalista com barra de progresso linear e **Card de Preview Vivo** no topo que reage em tempo real conforme o usuário digita o nome e testa cores/temas.

---

## Diferenciais de Engenharia

### Sincronização Temporizada de Preferências (Debounce)
Para evitar que o banco de dados (Supabase) sofra sobrecarga de requisições de rede enquanto o usuário alterna rapidamente entre cores e temas nas configurações, o sistema aplica o padrão **Local-First com Debounce de 1.5 segundos**. A interface muda de cor instantaneamente (0ms de feedback visual), mas o salvamento de persistência em nuvem só é enviado ao banco após o usuário cessar os cliques por 1.5s, reduzindo em até 90% as chamadas de API.

### Ledger Contábil e Triggers de Banco de Dados
A integridade matemática do limite de cartões de crédito, o recálculo de médias móveis de contas de consumo, a geração da janela rolante de 6 meses e o cascateamento reverso de deleções de faturas são implementados como **triggers transacionais em PL/pgSQL diretamente no banco de dados**, e não no cliente. Isso garante consistência contábil absoluta mesmo sob instabilidades de rede no navegador.

### Evitando o Anti-padrão de Layout Shifts (Timeout Guard)
O carregamento da SPA utiliza uma **Guarda de Tempo Limite (Timeout Guard)** de 2.5 segundos na inicialização. Caso a rede oscile, o sistema aborta a espera ativa de rede, carrega as preferências salvas no `localStorage` de forma síncrona e destrava a tela de carregamento, garantindo que o usuário nunca fique preso em loaders infinitos e eliminando piscadas de estilos.

### Segurança, Anonimização e Isolamento Multilocatário
*   **Multi-Tenant com Cache STABLE no PostgreSQL:** O controle de visibilidade familiar e a consolidação de saldos são executados no banco de dados via Row-Level Security (RLS) apoiado por funções com diretiva `STABLE` e índices B-Tree compostos, garantindo a resolução de permissões piramidais em menos de 3 milissegundos sem sobrecarga de subconsultas.
*   **Storage Tenant Isolation:** Toda a infraestrutura de arquivos e anexos de comprovantes no Supabase Storage utiliza **políticas RLS de isolamento de pastas criptograficamente vinculadas ao ID do usuário autenticado**, combinada com a substituição automatizada de nomes originais por UUIDs randômicos para neutralizar ataques de injeção de caminho (*Path Traversal*).
*   **Sanitização de PII no Copilot:** O motor de IA higieniza previamente CPFs, e-mails, chaves Pix e sequências de cartões antes do envio do snapshot analítico (<300 tokens), protegendo a privacidade sob a LGPD.
*   **Desmontagem Chaveada (`key={userId}`):** A árvore inteira de provedores e layouts é desmontada e recriada pelo React a cada troca de sessão/logout, garantindo zero vazamento de dados residuais em memória (*Session Bleeding*).

---

## Stack Tecnológica

*   **Frontend:** React 18 + TypeScript 5
*   **Estilização:** Tailwind CSS 3 (Dynamic CSS Variables RGB + Dark Mode custom selectors)
*   **Dev Server & Bundler:** Vite 5
*   **Banco de Dados & Backend:** PostgreSQL via Supabase (RLS Policies, Triggers PL/pgSQL e RPCs)
*   **Serverless Edge Functions:** Deno Runtime na borda do Supabase
*   **Inteligência Artificial:** Google Gemini 1.5 Flash (via proxy seguro na Edge)
*   **Mapeamento de Cores:** Canal Alfa dinâmico (RGB custom parameters)
*   **Gráficos & BI:** Recharts (grades de contraste adaptativo integradas via CSS variables)
*   **Animações:** Framer Motion (transições `ease-out-expo` de 300ms)
*   **Geração de PDF:** jsPDF (relatórios detalhados e gerenciais)
*   **Testes Automatizados:** Vitest (suíte completa de testes de amortização e cálculos financeiros)

---
<div align="center">

# 💸 DinDin
### Controle Financeiro Inteligente de Alta Performance

[![Status](https://img.shields.io/badge/status-beta-orange?style=for-the-badge&logo=statuspage&logoColor=white)](https://github.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://supabase.com)

</div>

---

> [!WARNING]
> **Este projeto está em fase ativa de desenvolvimento (Versão Beta).**
> Funcionalidades estão sendo iteradas continuamente. Oscilações de comportamento ou indisponibilidades pontuais podem ocorrer.
>
> Encontrou um bug ou tem uma sugestão? Seu feedback é parte essencial do desenvolvimento.
> **[→ Abrir o Formulário de Feedback e Sugestões](https://docs.google.com/forms/d/e/1FAIpQLSfaRdefJx-2gDnsIzGJre2KArNhH1x2Cnce2aj3rX_PDFfxvA/viewform?usp=dialog)**

---

## O Problema

A maioria dos gerenciadores financeiros pessoais compartilha os mesmos pontos de atrito:

- **Inserção manual cansativa** — cada transação digitada individualmente, sem aproveitamento de extratos bancários existentes.
- **Projeção de caixa incompleta** — gastos de cartão de crédito fragmentados em parcelas futuras raramente aparecem na visão de planejamento junto com as contas a pagar.
- **Mistura de regimes** — histórico realizado e planejamento futuro convivem na mesma lista sem distinção visual, gerando ruído e decisões equivocadas.
- **Ausência de integridade contábil** — saldos exibidos frequentemente divergem dos reais porque a reconciliação não é automática.

---

## A Solução

**DinDin** é uma central de comando financeiro que unifica dois regimes contábeis em uma única interface coerente:

- **Regime de Caixa** — o histórico do que já aconteceu: transações liquidadas, faturas pagas, extratos conciliados.
- **Regime de Competência** — o mapa do que está por vir: parcelas futuras, faturas abertas, despesas recorrentes e projeções de saldo.

A separação é técnica e automática. O usuário vê o que importa para cada contexto — sem configuração manual de filtros complexos.

---

## Funcionalidades de Destaque

### 🔬 Importador Inteligente — Mesa de Cirurgia Financeira

Upload de extratos bancários nos formatos **OFX** e **CSV** com uma interface de mapeamento visual interativo. O sistema:

- detecta colunas automaticamente e permite remapeamento manual antes da importação;
- confronta os lançamentos importados com transações já existentes para sugerir reconciliações e evitar duplicatas;
- propaga categorias de lançamentos anteriores com base em descrição e fornecedor, eliminando trabalho repetitivo.

---

### 💳 Arquitetura de Cartões de Crédito

Gestão de cartões de crédito e débito com visualização estilo **Apple Wallet**. O sistema mantém:

- controle em tempo real do **limite disponível** por cartão, atualizado automaticamente a cada compra e pagamento;
- visão separada de faturas por competência — **abertas**, **fechadas**, **vencidas** e **futuras**;
- **conciliação atômica**: ao registrar o pagamento de uma fatura, todas as compras do período são liquidadas automaticamente e o limite é restaurado. Se o pagamento for desfeito, a operação reverte integralmente.

---

### 📅 Fluxo de Caixa Temporal

Linha do tempo financeira com agrupamento de compromissos por data de vencimento. Permite:

- visualizar a **evolução do saldo** ao longo de semanas ou meses à frente;
- identificar **alertas preditivos** de vencimentos próximos e potenciais estouros de orçamento por categoria;
- registrar ou ajustar previsões diretamente na linha do tempo sem abrir formulários adicionais.

---

### 🎨 Interface Contemporânea

Layout responsivo baseado em **Glassmorphism** — superfícies com transparência sutil, sombras bem calibradas e tipografia de alta legibilidade. O design é calibrado para minimizar a sobrecarga cognitiva em sessões de revisão financeira prolongadas, com:

- modo de privacidade que oculta todos os valores monetários com um clique;
- dashboard personalizável com widgets reordenáveis por drag-and-drop;
- tema visual consistente em todas as views, do dashboard aos relatórios.

---

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Interface | React 18 + TypeScript 5 |
| Estilização | Tailwind CSS 3 |
| Build & Dev Server | Vite 5 |
| Banco de Dados | PostgreSQL via Supabase |
| Autenticação | Supabase Auth (JWT) |
| Gráficos | Recharts |
| Animações | Framer Motion |
| Geração de PDF | jsPDF |
| Parsing de Extratos | PapaParse |
| Inteligência Artificial | Google GenAI |
| Distribuição | Progressive Web App (PWA) |

---

## Diferenciais de Engenharia

### Ledger Contábil Confiável

O controle de limites de cartão de crédito e a reversão de pagamentos de fatura são implementados diretamente como **triggers no banco de dados PostgreSQL**, não no código da aplicação. Isso garante que a integridade contábil seja mantida mesmo em cenários de falha parcial, acesso concorrente ou atualizações futuras no client-side.

### Saldos Derivados em Tempo Real

Os saldos de contas bancárias são calculados por **views SQL otimizadas** que agregam receitas, despesas e transferências dinamicamente. Não há escrita redundante de saldos em tabelas separadas — o número que o usuário vê é sempre o resultado matemático exato das transações registradas.

### Processamento Otimizado no Cliente

Dados secundários do Dashboard — como alertas de orçamento por categoria, agenda de vencimentos dos próximos 7 dias e totais derivados — são calculados via **algoritmos em memória** sobre o payload já carregado, sem requisições HTTP adicionais. A estratégia reduz a latência percebida e o consumo de rede em sessões de revisão frequente.

### Imutabilidade de Registros Auditados

Transações consolidadas em faturas pagas são protegidas por **guards de imutabilidade** na camada de serviço. Qualquer tentativa de mutação financeira nesses registros é rejeitada com erro explícito antes de alcançar o banco de dados.

---

## Screenshots

> As capturas de tela abaixo serão atualizadas nas próximas versões estáveis.

### Dashboard Principal

![Dashboard Principal — Visão geral de saldo, transações recentes e widgets](url-da-imagem-dashboard)

---

### Importador Inteligente

![Importador Inteligente — Interface de mapeamento de colunas e reconciliação de extratos](url-da-imagem-importador)

---

### Carteira de Cartões

![Carteira de Cartões — Visão de faturas abertas, fechadas e controle de limite disponível](url-da-imagem-carteira)

---

## Roadmap

| Prioridade | Iniciativa |
|---|---|
| 🔵 Planejada | **Integração com Open Finance** — Conexão com APIs bancárias brasileiras para importação automática de extratos sem upload manual de arquivos |
| 🔵 Planejada | **Relatórios de Patrimônio e Investimentos** — Visão consolidada de aportes, rendimentos e evolução de carteira de investimentos ao longo do tempo |
| 🟡 Em avaliação | **Categorização Autônoma por IA** — Modelo de linguagem local para inferência automática de categorias a partir de descritivos bancários complexos e abreviados |
| 🟡 Em avaliação | **Metas Financeiras com Simulação de Cenários** — Projeção de prazo e aportes necessários para atingir objetivos com base no fluxo de caixa atual e simulações de renda/despesa |

---

## Acesso e Contato

| Canal | Link |
|---|---|
| 🌐 Aplicação em produção | `https://dindin.app` *(em breve)* |
| 🐛 Bugs e sugestões de produto | [Formulário de Feedback](https://docs.google.com/forms/d/e/1FAIpQLSfaRdefJx-2gDnsIzGJre2KArNhH1x2Cnce2aj3rX_PDFfxvA/viewform?usp=dialog) |
| 📬 Contato com mantenedores | Abrir uma [Issue](https://github.com) neste repositório |

---

<div align="center">

Feito com foco em integridade de dados e experiência do usuário.

</div>

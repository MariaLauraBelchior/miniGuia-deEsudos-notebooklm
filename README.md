# 📘 Miniguia de Estudos: Reserva de Emergência para Baixa Renda com NotebookLM

## 🎯 Contexto e Objetivos
Este repositório foi desenvolvido como o Desafio de Projeto da DIO sobre aprendizagem ativa utilizando a IA **NotebookLM** do Google. O foco central deste estudo é a viabilização e a matemática por trás da construção de uma reserva de emergência para trabalhadores que recebem um salário mínimo, adaptando as teorias financeiras tradicionais à realidade do orçamento restrito.

*   **Tema Escolhido:** Formação de reserva de emergência para quem recebe um salário mínimo.
*   **Objetivos de Estudo:**
    1. Identificar o valor ideal da reserva de emergência baseado nos custos fixos de quem recebe um salário mínimo.
    2. Descobrir estratégias de micro-poupança e corte de gastos supérfluos aplicáveis a orçamentos apertados.
    3. Mapear os ativos mais seguros e acessíveis (com aplicação mínima baixa e liquidez diária) citados pelas fontes oficiais.

---

## 📚 Curadoria de Fontes
Os documentos abaixo foram selecionados por serem públicos, gratuitos e emitidos por órgãos oficiais de regulação financeira no Brasil:

1.  **Caderno de Educação Financeira: Gestão de Finanças Pessoais (Banco Central do Brasil)** | [Acessar PDF Oficial](https://bcb.gov.br)
2.  **Guia CVM do Investidor: Edição Básica (Comissão de Valores Mobiliários)** | [Acessar Portal CVM](https://investidor.gov.br)
3.  **Guia de Bolso sobre Renda Fixa e Tesouro Direto (Secretaria do Tesouro Nacional)** | [Acessar Tesouro Direto](https://tesourodireto.com.br)

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

### 🧪 Testes e Variações de Prompts

#### Teste 1: Abordagem Tradicional (Falhou no Alinhamento de Contexto)
*   **Prompt enviado:** *"Qual o valor recomendado pelas fontes para uma reserva de emergência?"*
*   **Resultado da IA:** A IA respondeu que o ideal é acumular de 6 a 12 meses de despesas. 
*   **Crítica Técnica:** Resposta correta do ponto de vista teórico geral, mas pouco realista e desmotivadora para quem ganha um salário mínimo e tenta iniciar com valores muito baixos.

#### Teste 2: Abordagem com Engenharia de Contexto e Restrição (Sucesso Absoluto)
*   **Prompt enviado:** 
    > "Atue como um educador financeiro especialista em inclusão e baixa renda. Com base estritamente nos documentos fornecidos, crie uma estratégia de micro-poupança progressiva para alguém que ganha exatamente um salário mínimo. Como as fontes sugerem o corte de despesas supérfluas e a priorização da poupança/investimento inicial sem comprometer a subsistência básica?"
*   **Resultado da IA:** A IA extraiu das fontes do Banco Central conceitos sobre 'pequenos gastos diários invisíveis', sugeriu focar primeiro no cálculo de 3 meses de despesas essenciais (em vez de 6 a 12) e listou o Tesouro Selic e CDBs de liquidez diária com investimento mínimo a partir de R$ 1,00 a R$ 30,00 como alternativas viáveis descritas nos manuais.

### 🩸 Cicatrizes do Processo (Troubleshooting)
*   **Problema 1 (Alucinação de Produtos):** Inicialmente, ao perguntar onde investir, a IA sugeriu caixinhas digitais de bancos específicos que não constavam nas minhas fontes oficiais do Banco Central e CVM.
    *   *Como resolvi:* Refinei o prompt inserindo a trava: *"Ignore marcas de bancos comerciais atuais. Cite apenas as categorias genéricas de investimentos (ex: títulos públicos, depósitos a prazo) descritas estritamente nos materiais anexados e aponte em qual documento/página você encontrou"*.
*   **Problema 2 (Falta de contextualização do salário mínimo):** O NotebookLM insistia em aplicar a regra 50/30/20 automaticamente. No salário mínimo, essa divisão é matemática e socialmente inviável na maioria das capitais.
    *   *Como resolvi:* Forcei a IA a analisar o conceito de "despesas de sobrevivência versus despesas de escolha" contido no Caderno do Banco Central, priorizando a segurança física antes do investimento.

---

## 📝 Miniguia de Estudo (Entrega Final Consolidada)

### 📂 Resumos Estruturados
*   **Diagnóstico e Orçamento Restrito:** O Caderno do Banco Central enfatiza que a formação da reserva começa com o mapeamento de pequenos vazamentos financeiros. Para quem ganha um salário mínimo, economias centavo a centavo (como tarifas bancárias desnecessárias ou juros de contas atrasadas) geram o capital semente para a reserva.
*   **A Regra dos Três Meses Iniciais:** Em vez da meta tradicional de 6 meses, as fontes de inclusão financeira sugerem fracionar o objetivo. A primeira meta deve cobrir os custos fixos mínimos de sobrevivência por 3 meses, tornando o plano atingível a curto prazo.
*   **Destino Prático do Dinheiro:** De acordo com os manuais da CVM e Tesouro Nacional, o dinheiro da reserva de quem tem orçamento apertado **nunca** deve buscar rentabilidade alta em detrimento do risco. Deve focar estritamente em:
    1. Baixíssimo risco (títulos garantidos pelo governo ou FGC).
    2. Liquidez D+0 ou D+1 (resgate imediato em caso de emergência médica ou desemprego).

### 📖 Glossário de Conceitos Aprendidos
*   **Liquidez Diária:** A velocidade com que você consegue transformar o seu investimento de volta em dinheiro em mãos sem perder valor. Essencial para emergências.
*   **Custos de Sobrevivência (ou Essenciais):** Gastos estritamente necessários para manter a integridade física e o teto (moradia, água, luz, alimentação básica). Diferem dos gastos de estilo de vida.
*   **Fundo Garantidor de Créditos (FGC):** Mecanismo de proteção citado no Guia CVM que protege depósitos em contas e CDBs até determinado valor, garantindo segurança ao pequeno poupador.
*   **Tesouro Selic:** Título público de baixo risco que acompanha a taxa básica de juros, indicado para reserva por permitir aportes baixos e resgate rápido.

### 🔄 Prompts Reutilizáveis para Revisão Futura
1. `Gere um checklist de 5 passos com base no material do Banco Central para identificar e cortar tarifas bancárias ou assinaturas ocultas no meu orçamento.`
2. `Atue como um avaliador crítico. Se eu tiver apenas R$ 20,00 por mês para poupar do meu salário mínimo, qual o passo a passo exato ditado pelas fontes da CVM e Tesouro para aplicar esse dinheiro com segurança?`
3. `Crie um questionário rápido com 3 situações cotidianas de emergência (ex: geladeira quebrada, remédio urgente) e use os textos para explicar qual a lógica de uso da reserva em cada caso.`

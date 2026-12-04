# GTD - Getting Things Done

O **Getting Things Done (GTD)** é um método de produtividade criado por **David Allen** para ajudar pessoas a organizar compromissos, ideias, tarefas e projetos de forma confiável.

A premissa central do GTD é:

> Sua mente foi feita para ter ideias, não para armazená-las.

Ao invés de tentar lembrar de tudo, você cria um sistema externo confiável para capturar, organizar e executar suas tarefas.

---

# O Problema Que o GTD Resolve

Quando acumulamos tarefas, compromissos e preocupações na cabeça, surgem problemas como:

- Sobrecarga mental
- Estresse
- Ansiedade
- Esquecimentos
- Falta de foco
- Sensação de estar sempre atrasado

Exemplo:

```text
Preciso:

- Marcar consulta
- Responder cliente
- Estudar IA
- Atualizar o site
- Comprar material
- Planejar marketing
- Pagar uma conta
- Corrigir um bug
```

Enquanto tudo permanece na mente, ela continua consumindo energia para tentar lembrar de cada item.

---

# O Objetivo do GTD

O objetivo do método é atingir o que David Allen chama de:

## Mente Como Água

```text
Uma mente calma,
focada,
presente
e preparada para agir.
```

Assim como a superfície de um lago responde naturalmente a cada estímulo e retorna ao estado de tranquilidade.

---

# Os 5 Passos do GTD

O sistema é composto por cinco etapas.

```mermaid
flowchart LR

A[Capturar] --> B[Esclarecer]

B --> C[Organizar]

C --> D[Refletir]

D --> E[Executar]
```

---

# 1. Capturar

Tudo o que chama sua atenção deve ser capturado em um local confiável.

Exemplos:

- Ideias
- Compromissos
- Projetos
- Tarefas
- Lembretes
- Problemas

Ferramentas possíveis:

- Obsidian
- Aplicativo de notas
- Agenda
- Planner
- Papel
- Caixa de entrada digital

---

## Exemplos

```text
"Preciso estudar Flutter"

"Criar tela de login"

"Ligar para fornecedor"

"Planejar campanha de marketing"

"Criar chatbot para a barbearia"
```

Tudo vai para a caixa de entrada.

---

# 2. Esclarecer

Agora você analisa cada item capturado.

Pergunta principal:

```text
Existe alguma ação a ser tomada?
```

---

## Não Existe Ação

O item pode ser:

### Lixo

```text
Descartar
```

---

### Referência

```text
Guardar para consulta futura
```

Exemplo:

```text
Artigo interessante sobre IA
```

---

### Talvez / Algum Dia

```text
Guardar para avaliar depois
```

Exemplo:

```text
Aprender espanhol
Criar canal no YouTube
```

---

## Existe Ação

Pergunta:

```text
Qual é a próxima ação física e visível?
```

Exemplo:

Errado:

```text
Criar aplicativo
```

Correto:

```text
Desenhar a tela inicial
```

---

# Regra dos 2 Minutos

Se a tarefa leva menos de 2 minutos:

✅ Faça imediatamente.

Exemplos:

- Confirmar um horário
- Responder uma mensagem
- Arquivar um documento

---

# 3. Organizar

Após esclarecer, cada item deve ser colocado no lugar correto.

```mermaid
flowchart TD

A[Nova Tarefa] --> B{Menos de 2 minutos?}

B -->|Sim| C[Fazer Agora]

B -->|Não| D{Existe Data?}

D -->|Sim| E[Calendário]

D -->|Não| F[Lista de Próximas Ações]
```

---

# Principais Categorias

## Próximas Ações

Tarefas executáveis.

Exemplos:

```text
Criar tela de login

Definir identidade visual

Configurar banco de dados
```

---

## Projetos

Qualquer resultado que exija mais de uma ação.

Exemplos:

```text
Lançar aplicativo da barbearia

Criar site institucional

Implementar CRM
```

---

## Aguardando Resposta

Itens dependentes de terceiros.

Exemplos:

```text
Aguardar orçamento

Aguardar resposta do cliente

Aguardar aprovação do projeto
```

---

## Calendário

Itens com data específica.

Exemplos:

```text
Reunião
Consulta médica
Pagamento
Entrega
```

---

## Algum Dia / Talvez

Ideias futuras.

Exemplos:

```text
Criar curso online

Lançar podcast

Abrir nova unidade
```

---

# 4. Refletir

O sistema precisa ser revisado regularmente.

Sem revisão, ele perde confiabilidade.

---

## Revisão Diária

Perguntas:

```text
O que preciso fazer hoje?

Quais são minhas prioridades?

O que está atrasado?
```

---

## Revisão Semanal

Perguntas:

```text
Quais projetos estão ativos?

Quais próximos passos existem?

Existe algo esquecido?

Quais objetivos continuam relevantes?
```

---

# Revisão Semanal GTD

```mermaid
flowchart TD

A[Revisão Semanal]

A --> B[Esvaziar Caixa de Entrada]

A --> C[Revisar Projetos]

A --> D[Atualizar Próximas Ações]

A --> E[Limpar Calendário]

A --> F[Revisar Algum Dia / Talvez]
```

---

# 5. Executar

Agora você escolhe a melhor tarefa para o momento.

A decisão é baseada em:

### Contexto

```text
Onde estou?
```

Exemplo:

- Computador
- Escritório
- Casa
- Rua

---

### Tempo Disponível

```text
Quanto tempo tenho?
```

Exemplo:

```text
10 minutos
30 minutos
2 horas
```

---

### Energia Disponível

```text
Estou cansado ou concentrado?
```

---

### Prioridade

```text
O que gera mais resultado?
```

---

# Fluxo Completo do GTD

```mermaid
flowchart TD

A[Capturar Tudo]

A --> B[Esclarecer]

B --> C{É acionável?}

C -->|Não| D[Descartar]

C -->|Não| E[Referência]

C -->|Não| F[Algum Dia]

C -->|Sim| G{Leva menos de 2 minutos?}

G -->|Sim| H[Fazer Agora]

G -->|Não| I{Delegável?}

I -->|Sim| J[Aguardando Resposta]

I -->|Não| K{Possui Data?}

K -->|Sim| L[Calendário]

K -->|Não| M[Próximas Ações]
```

---

# Aplicação na Antigravity

## Projetos

```text
Desenvolver App da Barbearia

Criar Programa de Fidelidade

Implementar Automações com IA

Criar Site Oficial

Integrar WhatsApp
```

---

## Próximas Ações

```text
Desenhar tela inicial

Criar banco de dados

Definir cores da marca

Criar landing page
```

---

## Aguardando

```text
Resposta do designer

Orçamento do servidor

Aprovação do cliente
```

---

## Algum Dia / Talvez

```text
Aplicativo para smartwatch

Programa de franquias

Plataforma EAD para barbeiros
```

---

# GTD + Matriz de Eisenhower

### GTD

Define:

```text
Tudo o que precisa ser feito.
```

### Eisenhower

Define:

```text
O que é mais importante.
```

Fluxo:

```mermaid
flowchart LR

A[Capturar com GTD]

A --> B[Organizar]

B --> C[Priorizar com Eisenhower]

C --> D[Executar]
```

---

# GTD + Time Blocking

### GTD

Fornece a lista de ações.

### Time Blocking

Reserva o horário na agenda.

Exemplo:

```text
Projeto:
Aplicativo da Barbearia

Próxima ação:
Criar tela de login

Bloco:
08:00 às 10:00
```

---

# Benefícios do GTD

✅ Menos estresse

✅ Menos esquecimentos

✅ Clareza mental

✅ Melhor organização

✅ Maior produtividade

✅ Melhor tomada de decisão

✅ Mais foco

✅ Controle sobre projetos complexos

✅ Visão clara de prioridades

---

# Erros Comuns

## Tentar guardar tudo na memória

A mente não é uma lista de tarefas.

---

## Capturar mas não processar

Uma caixa de entrada cheia gera caos.

---

## Não fazer revisão semanal

Sem revisão o sistema se torna desatualizado.

---

## Criar tarefas vagas

Exemplo:

❌

```text
Trabalhar no aplicativo
```

✅

```text
Criar tela de cadastro de clientes
```

---

# Princípio Fundamental

> Você não precisa lembrar de tudo.
> 
> Você precisa confiar no seu sistema para lembrar por você.

Quando sua mente deixa de armazenar tarefas e passa a focar em executá-las, a produtividade aumenta e o estresse diminui.

---

# Resumo Rápido

```text
GTD
→ Capturar e organizar tudo

Eisenhower
→ Priorizar

Time Blocking
→ Reservar horários

Time Boxing
→ Limitar o tempo investido

Pomodoro
→ Manter foco durante a execução
```

---

# Fórmula do GTD

```text
Capturar
    +
Esclarecer
    +
Organizar
    +
Refletir
    +
Executar
    =
Controle e Tranquilidade
```

> Sua mente deve ser um lugar para criar ideias, não para armazenar lembretes.
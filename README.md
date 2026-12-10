# Bootcamp DIO Cibersegurança - GuardAI

## Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto prático desenvolvido para o Bootcamp **Santander - Cibersegurança do Zero à Prática** da [DIO](https://dio.me).

---

## Objetivo do Projeto

Construir e configurar uma extensão de segurança personalizada (**Agent Skill**) para um agente inteligente (**Hermes Agent**), capacitando-o a realizar análises defensivas de código, identificar vulnerabilidades comuns, classificar riscos e propor correções seguras.

> **Aviso Ético:** Todo o conteúdo deste repositório tem finalidade estritamente educacional e defensiva, voltado à prevenção de falhas e boas práticas de desenvolvimento seguro.

---

## Tecnologias Utilizadas

* **Agente de IA:** Hermes Agent (`hermes-agent`)
* **Gerenciamento de Ambiente:** Python + `uv`
* **Padrão de Extensão:** Agent Skills (`SKILL.md` com metadados YAML e instruções em Markdown)
* **Editor:** VS Code

---

## Estrutura do Repositório

```text
desafio-guardai/
├── assets/                          # Prints de evidência do laboratório
├── skills/
│   └── guardai-security/
│       └── SKILL.md                 # Extensão de segurança personalizada
├── .gitignore
└── README.md
```

---

## Passo a Passo e Evidências

### 1. Instalação e Configuração do Hermes Agent

Configuração do ambiente local no Windows utilizando o repositório oficial do Hermes Agent e o assistente de setup (`hermes setup`):

![Setup do Hermes Agent](assets/01-setup-hermes.png)
*Figura 1: Configuração inicial do Hermes Agent concluída no terminal.*

---

### 2. Criação da Extensão de Segurança (`SKILL.md`)

Desenvolvimento da skill `guardai-security` com foco em triagem de código, classificação de severidade, impacto na tríade CIA e recomendações de correção defensiva:

![Estrutura da Skill GuardAI - Parte 1](assets/02a-skill-parte1.png)
*Figura 2a: Cabeçalho e gatilhos da extensão de segurança (`SKILL.md`).*

![Estrutura da Skill GuardAI - Parte 2](assets/02b-skill-parte2.png)
*Figura 2b: Fluxo de análise — entendimento do cenário e explicação do conceito.*

![Estrutura da Skill GuardAI - Parte 3](assets/02c-skill-parte3.png)
*Figura 2c: Fluxo de análise — avaliação de risco, impacto, probabilidade e severidade.*

![Estrutura da Skill GuardAI - Parte 4](assets/02d-skill-parte4.png)
*Figura 2d: Processo de investigação e recomendação de melhorias defensivas.*

![Estrutura da Skill GuardAI - Parte 5](assets/02e-skill-parte5.png)
*Figura 2e: Verificação do aprendizado e formato estruturado das respostas.*

![Estrutura da Skill GuardAI - Parte 6](assets/02f-skill-parte6.png)
*Figura 2f: Regras de conduta defensiva da skill.*

---

### 3. Teste Prático de Análise de Vulnerabilidades

Validação do agente analisando um trecho de código ou configuração de teste e retornando o relatório com risco, impacto e correção segura:

![Teste prático do GuardAI](assets/03-teste-analise-vulnerabilidade.png)
*Figura 3: GuardAI identificando riscos e sugerindo a correção defensiva.*

---

## Conclusão

A criação de extensões baseadas em `SKILL.md` mostra como agentes de IA podem ser especializados para atuar como apoio na revisão de segurança e detecção precoce de vulnerabilidades, reforçando boas práticas como validação de entradas, proteção de credenciais e princípio do menor privilégio.

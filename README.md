# 🤖 JarvisAI

> **Um agente de inteligência artificial local, open source e orientado a ferramentas, desenvolvido para compreender, planejar e executar tarefas reais de forma segura e transparente.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-blue)
![Versão](https://img.shields.io/badge/version-v5.1-green)
![Python](https://img.shields.io/badge/python-3.10+-blue)
![Licença](https://img.shields.io/badge/license-MIT-success)

---

# Sobre o projeto

O **JarvisAI** é um projeto open source desenvolvido com o objetivo de criar um agente de inteligência artificial pessoal executado totalmente de forma local.

Diferente de um chatbot tradicional, o JarvisAI utiliza um modelo de linguagem (LLM) apenas como parte do sistema. O núcleo do projeto é responsável por interpretar solicitações, utilizar ferramentas reais, manter memória de contexto e executar tarefas de forma segura.

Nosso objetivo é construir um agente capaz de auxiliar no desenvolvimento de software, automatizar tarefas e evoluir continuamente mantendo o usuário no controle.

---

# Estado atual do projeto

> **Status:** Em desenvolvimento ativo.

Atualmente o projeto possui:

- Conversação utilizando LLM local.
- Memória persistente de projeto.
- Sistema de ferramentas.
- Execução segura com confirmação.
- Manipulação de arquivos e diretórios.
- Execução de comandos do sistema.
- Editor Seguro com criação automática de backup.
- Comandos internos de gerenciamento.

Todas essas funcionalidades encontram-se operacionais e em evolução contínua.

---

# Filosofia

O JarvisAI foi criado seguindo alguns princípios fundamentais.

- Segurança acima da autonomia.
- Transparência em todas as ações.
- Execução local sempre que possível.
- Código aberto.
- Evolução incremental.
- Arquitetura modular.
- Memória para auxiliar, nunca para substituir o usuário.

---

# Arquitetura

O fluxo atual do sistema pode ser resumido da seguinte forma:

Usuário

↓

Jarvis Core

↓

LLM Local

↓

Ferramentas

↓

Resultado

↓

Resposta ao usuário

---

# Tecnologias

- Python
- Ollama
- Modelos LLM locais
- JSON
- Git

---

# Estrutura atual

```text
JarvisAI/
├── jarvis.py
├── ferramentas/
├── memoria/
├── config/
├── docs/
├── README.md
├── CHANGELOG.md
├── ROADMAP.md
└── LICENSE
```

---

# Instalação

Clone o repositório:

```bash
git clone https://github.com/filipe-amancio/JarvisAI.git
```

Entre na pasta:

```bash
cd JarvisAI
```

Crie o ambiente virtual:

```bash
python -m venv .venv
```

Ative o ambiente:

Windows

```bash
.venv\Scripts\activate
```

Linux/macOS

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute:

```bash
python jarvis.py
```

---

# Roadmap

## V5.2

- Registro de Ferramentas
- Sistema de Permissões
- Identidade do Jarvis

## V5.3

- Histórico operacional
- Memória inteligente

## V6

- Planejamento de tarefas
- Execução de fluxos completos

## V7

- Agente de desenvolvimento

## V8

- Agente pessoal de IA

---

# Documentação

A documentação completa encontra-se na pasta **docs/**.

Ela será organizada em documentos independentes.

- PROJECT.md
- ARCHITECTURE.md
- PHILOSOPHY.md
- DEVELOPMENT.md
- MEMORY.md
- TOOLS.md
- SECURITY.md

---

# Contribuindo

O projeto encontra-se em desenvolvimento ativo.

Sugestões, melhorias e correções são bem-vindas.

Consulte o arquivo **CONTRIBUTING.md** para conhecer o fluxo de contribuição.

---

# Licença

Este projeto está licenciado sob a licença MIT.

Consulte o arquivo LICENSE.

---

# Aviso

Este projeto ainda está em desenvolvimento.

Novas funcionalidades são adicionadas continuamente e algumas estruturas poderão ser modificadas durante a evolução da arquitetura.

Nosso compromisso é manter a compatibilidade sempre que possível e documentar todas as mudanças importantes no CHANGELOG.

---

# Nossa visão

Nosso objetivo não é criar apenas mais um chatbot.

Queremos construir um verdadeiro **Agente de Inteligência Artificial Pessoal**, capaz de compreender projetos, manter contexto, utilizar ferramentas reais e trabalhar continuamente ao lado do usuário.

# 🤖 JarvisAI

> **Um agente IA local, inteligente e seguro que conversa, pensa e age.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento%20ativo-blue?style=flat-square)
![Versão](https://img.shields.io/badge/versão-5.1-brightgreen?style=flat-square)
![Python](https://img.shields.io/badge/python-3.8%2B-blue?style=flat-square)
![Licença](https://img.shields.io/badge/licença-MIT-green?style=flat-square)

---

## 📖 Apresentação

**JarvisAI** é um agente de inteligência artificial local que funciona como um assistente inteligente e seguro para seu computador. Inspirado no JARVIS do Homem de Ferro, ele combina processamento de linguagem natural com execução de ações reais em seu sistema de forma segura e controlada.

Diferente de chatbots comuns, JarvisAI:
- 🧠 **Pensa e planeja**: Utiliza um loop completo IA → Ferramenta → IA
- 🔒 **É seguro**: Pede autorização antes de executar ações sensíveis
- 💾 **Tem memória**: Mantém contexto persistente do seu projeto
- 🛠️ **Executa ações reais**: Gerencia arquivos, pastas e comandos
- 🚀 **É rápido**: Roda localmente com modelos pequenos eficientes
- 📍 **Tem autonomia**: Analisa o próprio projeto e toma decisões

---

## ⚡ Status Atual (V5.1)

### ✅ Núcleo Implementado

| Componente | Status | Descrição |
|-----------|--------|-----------|
| **Loop IA → Ferramenta → IA** | ✅ | Sistema de decisão circulante completo |
| **JSON de Decisão** | ✅ | Estruturação inteligente de decisões |
| **Memória de Projeto** | ✅ | Contexto persistente entre sessões |
| **Comando `/analisar`** | ✅ | Auto-análise do projeto em tempo real |
| **Execução Segura** | ✅ | Validação e autorização de ações |

### ✅ Ferramentas Disponíveis

```
listar_pasta           Listar conteúdo de diretórios
ler_arquivo            Ler e analisar arquivos
verificar_caminho      Validar paths do sistema
criar_pasta            Criar novos diretórios
executar_comando       Rodar comandos do terminal
escrever_arquivo ⭐    Criar e modificar arquivos (estrela!)
```

### 🎯 Funcionalidades Principais

- ✅ Conversa natural usando LLM local (Ollama, LocalAI, etc.)
- ✅ Memória persistente de contexto e histórico
- ✅ Auto-análise inteligente do projeto com `/analisar`
- ✅ Execução de ferramentas com confirmação prévia
- ✅ Gerenciamento seguro de arquivos e pastas
- ✅ Logging detalhado de todas as operações
- ✅ Interface interativa e responsiva
- ✅ Tratamento robusto de erros

---

## 🏗️ Arquitetura Implementada

### Diagrama do Sistema

```
┌─────────────────────────────────────────────────────┐
│                   JarvisAI V5.1                      │
├─────────────────────────────────────────────────────┤
│                                                       │
│  ┌──────────────┐      ┌──────────────┐             │
│  │   Interface  │      │   LLM Local  │             │
│  │  (Terminal)  │◄────►│  (Ollama)    │             │
│  └──────────────┘      └──────────────┘             │
│         ▲                                             │
│         │                                             │
│  ┌──────┴────────────────────────────┐              │
│  │                                    │              │
│  │  🧠 Loop de Decisão Inteligente    │              │
│  │  IA → JSON → Ferramentas → IA     │              │
│  │                                    │              │
│  └──────┬────────────────────────────┘              │
│         │                                             │
│  ┌──────▼─────────────────────────────┐             │
│  │   📦 Ferramentas (6 disponíveis)    │             │
│  ├────────────────────────────────────┤             │
│  │ • listar_pasta                      │             │
│  │ • ler_arquivo                       │             │
│  │ • escrever_arquivo ⭐               │             │
│  │ • criar_pasta                       │             │
│  │ • executar_comando                  │             │
│  │ • verificar_caminho                 │             │
│  └────────────────────────────────────┘             │
│                                                       │
│  ┌─────────────────────────────────────┐            │
│  │  💾 Memória Persistente              │            │
│  │  • Contexto do Projeto               │            │
│  │  • Histórico de Conversas            │            │
│  │  • Estados e Configurações           │            │
│  └─────────────────────────────────────┘            │
│                                                       │
└─────────────────────────────────────────────────────┘
```

### Fluxo de Execução

1. **Entrada**: Usuário envia comando ou pergunta
2. **Análise**: LLM processa e gera JSON de decisão
3. **Validação**: Sistema verifica se precisa executar ferramentas
4. **Confirmação**: Solicita autorização para ações sensíveis
5. **Execução**: Executa ferramenta solicitada
6. **Feedback**: Retorna resultado ao LLM
7. **Resposta**: LLM formata resposta final ao usuário
8. **Memória**: Atualiza contexto persistente

---

## 💡 Tecnologias Utilizadas

### Backend
- **Python 3.8+** - Linguagem principal
- **Ollama / LocalAI** - LLM local (Mistral, Llama2, etc.)
- **JSON** - Estruturação de decisões
- **SQLite** - Memória persistente
- **subprocess** - Execução segura de comandos

### Desenvolvimento
- **Type Hints** - Tipagem estática
- **Logging** - Rastreamento de operações
- **unittest** - Testes automatizados
- **Git** - Versionamento

---

## 📁 Estrutura do Projeto

```
jarvis-ai/
├── main.py                 # Ponto de entrada principal
├── config.py               # Configurações do projeto
├── requirements.txt        # Dependências Python
├── README.md               # Este arquivo
├── LICENSE                 # Licença MIT
│
├── core/
│   ├── __init__.py
│   ├── agent.py            # Classe principal do agente
│   ├── llm_interface.py    # Integração com LLM local
│   ├── decision_engine.py  # Engine de decisão (JSON)
│   └── memory.py           # Sistema de memória persistente
│
├── tools/
│   ├── __init__.py
│   ├── file_tools.py       # listar_pasta, ler_arquivo, escrever_arquivo
│   ├── directory_tools.py  # criar_pasta, verificar_caminho
│   ├── system_tools.py     # executar_comando
│   └── tool_registry.py    # Registro de todas as ferramentas
│
├── utils/
│   ├── __init__.py
│   ├── logger.py           # Sistema de logging
│   ├── security.py         # Validações de segurança
│   ├── validators.py       # Validadores gerais
│   └── helpers.py          # Funções auxiliares
│
├── memory/
│   ├── __init__.py
│   ├── context.py          # Gerenciamento de contexto
│   ├── history.py          # Histórico de conversas
│   └── db.py               # Operações de banco de dados
│
├── tests/
│   ├── __init__.py
│   ├── test_agent.py
│   ├── test_tools.py
│   ├── test_memory.py
│   └── test_security.py
│
└── docs/
    ├── ARCHITECTURE.md     # Documentação técnica detalhada
    ├── TOOLS.md            # Guia de ferramentas
    ├── API.md              # Referência da API
    └── EXAMPLES.md         # Exemplos de uso
```

---

## 🚀 Instalação e Execução

### Pré-requisitos

- **Python 3.8+** instalado
- **Ollama** ou **LocalAI** instalado e rodando localmente
- **Git** (opcional, para clonar o repositório)

### Passo 1: Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/jarvis-ai.git
cd jarvis-ai
```

### Passo 2: Criar Ambiente Virtual

```bash
# Linux/macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### Passo 3: Instalar Dependências

```bash
pip install -r requirements.txt
```

### Passo 4: Configurar o Projeto

Edite o arquivo `config.py` com suas preferências:

```python
# config.py
LLM_API_URL = "http://localhost:11434"  # URL do Ollama
LLM_MODEL = "mistral"                   # Modelo a usar
MEMORY_DB_PATH = "./memory/jarvis.db"   # Banco de dados
LOG_LEVEL = "INFO"                      # Nível de logging
```

### Passo 5: Executar JarvisAI

```bash
python main.py
```

Você verá:

```
🤖 JarvisAI V5.1 iniciado com sucesso!
🧠 Conectado a: Mistral (Ollama)
💾 Memória carregada
➜ Pronto para conversar...

Você: /help
```

### Comandos Principais

```
/help              Mostrar ajuda completa
/analisar          Analisar o projeto atual
/status            Ver status do sistema
/limpar            Limpar histórico
/sair              Encerrar
```

---

## 🤝 Como Contribuir

Adoramos contribuições! Se você quer ajudar a melhorar JarvisAI, aqui está como:

### 1. Fork o Repositório

```bash
# Clique no botão "Fork" no GitHub
```

### 2. Clone Seu Fork

```bash
git clone https://github.com/seu-usuario/jarvis-ai.git
cd jarvis-ai
```

### 3. Crie uma Branch para Sua Feature

```bash
git checkout -b feature/sua-feature-incrível
# ou para correções de bugs
git checkout -b bugfix/descrição-do-bug
```

### 4. Faça Suas Alterações

```bash
# Edite os arquivos necessários
# Adicione testes se aplicável
```

### 5. Teste Suas Mudanças

```bash
python -m pytest tests/
```

### 6. Commit e Push

```bash
git add .
git commit -m "feat: descrição clara da mudança"
git push origin feature/sua-feature-incrível
```

### 7. Abra um Pull Request

No GitHub, clique em "Compare & pull request" e descreva suas mudanças detalhadamente.

### Diretrizes de Contribuição

- ✅ Siga o padrão de código PEP 8
- ✅ Adicione testes para novas funcionalidades
- ✅ Atualize documentação se necessário
- ✅ Escreva commits descritivos em português
- ✅ Sempre crie uma branch nova para cada feature/fix
- ❌ Nunca altere a versão diretamente (será feito na release)

---

## 🗺️ Roadmap

### Fase 1 (V5.1) ✅ **ATUAL**
- [x] Loop IA → Ferramenta → IA completo
- [x] 6 ferramentas core implementadas
- [x] Memória persistente
- [x] Sistema de autorização
- [x] Execução segura

### Fase 2 (V6.0) 🔜 **PRÓXIMO**
- [ ] Interface Web (Dashboard)
- [ ] Suporte a múltiplos modelos simultaneamente
- [ ] Sistema de plugins customizáveis
- [ ] Integração com APIs externas
- [ ] Análise de performance
- [ ] Testes e CI/CD completos

### Fase 3 (V7.0) 📅 **FUTURO**
- [ ] Aprendizado adaptativo
- [ ] Suporte a múltiplos idiomas
- [ ] Sincronização em nuvem
- [ ] Marketplace de plugins
- [ ] Integração com IDEs
- [ ] Modo colaborativo

### Fase 4+ (V8.0+) 🚀 **Longo Prazo**
- [ ] Agentes especializados
- [ ] Automação avançada
- [ ] Capacidades de IA multimodal
- [ ] Integração com mais ferramentas
- [ ] Escalabilidade empresarial

---

## 🎯 Filosofia do Projeto

JarvisAI é construído sobre alguns princípios fundamentais:

### **1. Segurança em Primeiro Lugar**
Nenhuma ação sensível é executada sem confirmação explícita do usuário. Transparência total de operações.

### **2. Execução Local**
Privacidade garantida: todos os dados e processamento ficam em sua máquina. Sem envio para nuvem.

### **3. Simplicidade Poderosa**
Interface simples, mas motor poderoso. Fácil para iniciantes, flexível para especialistas.

### **4. Código Aberto**
Comunidade é fundamental. Código transparente e modificável por todos.

### **5. Evolução Contínua**
Feedback dos usuários guia o desenvolvimento. Melhorias incrementais e planejadas.

---

## 📄 Licença

JarvisAI é licenciado sob a **MIT License**. Você é livre para usar, modificar e distribuir este software, desde que inclua uma cópia da licença e atribuição.

[Ver LICENSE completa](./LICENSE)

---

## 🙏 Créditos

### Criadores

- **[Seu Nome]** - Idealizador e desenvolvedor principal

### Colaboradores

- Agradecimentos especiais à comunidade Python
- Inspirado em JARVIS (Marvel)
- Tecnologia de LLM por Ollama e comunidade open-source

### Reconhecimentos

- 🙌 Comunidade Python Brasil
- 🙌 Projeto Ollama
- 🙌 Comunidade de IA Open-Source

---

## ⚠️ Status: Em Desenvolvimento Ativo

**🚨 IMPORTANTE:** JarvisAI está em **desenvolvimento ativo e contínuo**. Isso significa:

- ✅ Novas funcionalidades sendo adicionadas regularmente
- ✅ Bugs podem ser descobertos e corrigidos rapidamente
- ✅ A API pode sofrer mudanças entre versões
- ⚠️ Use em produção com cuidado (faça testes primeiro!)
- 📝 Sempre consulte o CHANGELOG para mudanças recentes

Se encontrar problemas, reporte em [Issues](https://github.com/seu-usuario/jarvis-ai/issues).

---

## 📞 Suporte e Contato

- 💬 **Discussões**: [GitHub Discussions](https://github.com/seu-usuario/jarvis-ai/discussions)
- 🐛 **Bugs**: [Issue Tracker](https://github.com/seu-usuario/jarvis-ai/issues)
- 💌 **Email**: seu-email@example.com
- 🐦 **Twitter**: [@seu-twitter](https://twitter.com/seu-usuario)

---

## 📊 Estatísticas do Projeto

![GitHub stars](https://img.shields.io/github/stars/seu-usuario/jarvis-ai?style=social)
![GitHub forks](https://img.shields.io/github/forks/seu-usuario/jarvis-ai?style=social)
![GitHub issues](https://img.shields.io/github/issues/seu-usuario/jarvis-ai)
![GitHub pull requests](https://img.shields.io/github/issues-pr/seu-usuario/jarvis-ai)

---

<div align="center">

### ⭐ Se JarvisAI foi útil para você, considere dar uma estrela! ⭐

**Feito com ❤️ em Python**

[⬆ Voltar ao topo](#-jarvisai)

</div>

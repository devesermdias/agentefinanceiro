# agentefinanceiro

*# Finance AI Assistant

Assistente digital de relacionamento financeiro com IA generativa, desenvolvido em Python, com foco em experiência do usuário, clareza nas interações e respostas contextualizadas.

## Objetivo

Oferecer uma experiência conversacional para apoiar usuários em dúvidas financeiras do dia a dia, com funcionalidades como:

- FAQ inteligente
- Explicação de produtos financeiros
- Simulações demonstrativas
- Persistência de contexto da conversa
- Respostas claras, seguras e personalizadas

## Funcionalidades

- Interpretação de linguagem natural
- Respostas contextualizadas com IA
- Simulações simples de juros, parcelas e rendimento
- Histórico de conversa em sessão
- Base inicial de perguntas frequentes
- Interface amigável com Streamlit

## Tecnologias utilizadas

- Python
- Streamlit
- OpenAI API
- JSON
- Boas práticas de UX conversacional

## Estrutura do projeto

```bash
finance-ai-assistant/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── app.py
├── config.py
├── data/
│   └── faq.json
├── src/
│   ├── assistant.py
│   ├── prompts.py
│   ├── simulations.py
│   ├── context_manager.py
│   └── validators.py**


finance-ai-assistant/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── app.py
├── config.py
├── data/
│   └── faq.json
├── src/
│   ├── __init__.py
│   ├── assistant.py
│   ├── prompts.py
│   ├── simulations.py
│   ├── context_manager.py
│   └── validators.py
└── assets/
    └── logo.png

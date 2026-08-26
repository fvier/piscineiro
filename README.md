# 🚗 GPS Paraíba — Site Institucional e ERP

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-3.1.1-green?logo=flask)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?logo=bootstrap)
![Status](https://img.shields.io/badge/Status-Ativo-brightgreen)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.1.0-blue)

> Aplicação institucional e ERP comercial/financeiro da GPS Paraíba.

---

## 📌 Visão Geral

A aplicação apoia a operação comercial da **GPS Paraíba** e oferece:

- **Site institucional**: apresentação pública, planos, carrossel e links de atendimento.
- **Operação comercial**: usuários, vendas, ranking, comissionamento e validação.
- **Financeiro**: categorias, empresas, receitas e despesas.
- **Integrações**: APIs autenticadas para vendas e lançamentos financeiros.

O rastreamento veicular em tempo real é fornecido por um portal externo; este repositório não implementa telemetria ou comunicação com dispositivos GPS.

---

## 📐 Fluxo da Aplicação & Arquitetura (Mermaid)

```mermaid
graph TD
    User([Usuário / Frotista]) -->|Acessa WebApp| Flask[Aplicação Flask / run.py]
    Flask -->|Autenticação & Rotas| Blueprints[Apps Blueprints / pages]
    Blueprints -->|Renderiza Layouts| Templates[Jinja2 Templates / Bootstrap 5]
    Blueprints -->|Persistência de Dados| DB[(Banco de Dados / SQLite / PostgreSQL)]
    Flask -->|Persistência| Postgres[(PostgreSQL)]
    Flask -->|Link externo| Portal[Portal de rastreamento]
```

---

## 📊 Fluxo de Branches (Git Graph)

```mermaid
gitGraph
    commit id: "Initial Commit"
    commit id: "feat: setup rastrek flask"
    branch feature/telemetria
    checkout feature/telemetria
    commit id: "feat: adiciona dashboard de telemetria"
    checkout main
    merge feature/telemetria id: "merge: telemetria feature"
    commit id: "docs: adiciona README e governanca"
```

---

## 📁 Estrutura Oficial do Repositório

```text
GPS Paraiba/
├── README.md                          # Painel principal com visão geral, arquitetura e instruções
├── run.py                             # Ponto de entrada do servidor de desenvolvimento Flask
├── build.sh                           # Script de compilação e preparação do ambiente
├── gunicorn-cfg.py                    # Configuração para produção com servidor WSGI Gunicorn
├── requirements.txt                   # Dependências Python (Flask, SQLAlchemy, Jinja2, etc.)
├── apps/                              # Aplicação principal (Blueprints, Models, Views)
│   ├── config.py                      # Configurações de ambiente (Debug, Production, DB)
│   ├── pages/                         # Rotas e controladores das páginas
│   ├── static/                        # Ativos estáticos (CSS, JS, imagens, fornecedores)
│   └── templates/                     # Páginas HTML Jinja2 (layouts, partials e telas)
└── docs/                              # Governança, infraestrutura e sustentação
    ├── diretrizes_documentacao.md     # Normas editoriais, Git Graph e registros ADR
    ├── estrategia_execucao.md         # Estratégia Git, fluxo de branches e contribuição
    ├── migration_guide.md             # Guia de clonagem e onboarding em novas máquinas
    ├── ajuda_infra.md                 # Arquitetura, estrutura e comandos rápidos
    ├── postmortem.md                  # Registro incremental de incidentes
    ├── troubleshooting.md             # Solução de problemas comuns
    ├── politica_backup.md             # Política de backup 3-2-1 e sincronização
    ├── plano_personalizacao.md        # Roteiro de expansão de novas categorias
    └── prompt_ia.md                   # Contexto permanente para IA no repositório
```

---

## ⚡ Como Executar a Aplicação Localmente

### 1. Clonar o repositório
```bash
git clone git@github.com:fvier/rastreck.git
cd rastreck
```

### 2. Criar e ativar o ambiente virtual Python
```bash
python3 -m venv venv
source venv/bin/activate  # No Linux/Mac
# venv\Scripts\activate   # No Windows
```

### 3. Instalar as dependências
```bash
pip install -r requirements.txt
```

### 4. Executar a aplicação em modo de desenvolvimento
```bash
python3 run.py
```
Acesse a aplicação no navegador em `http://127.0.0.1:5000`.

## Banco de dados e produção

O desenvolvimento local pode usar SQLite com `DEBUG=True`. Em produção,
`SECRET_KEY`, `DATABASE_URL` e `API_INTEGRATION_KEY` são obrigatórias, e o banco deve ser PostgreSQL. O esquema é
controlado por Flask-Migrate:

```bash
flask db upgrade
```

Consulte [Deploy com PostgreSQL](docs/deploy_postgresql.md) para a primeira
publicação e para a transferência segura dos dados atuais.

---

## 📖 Documentação & Governança

- [Diretrizes de Documentação](docs/diretrizes_documentacao.md)
- [Estratégia de Execução & Git](docs/estrategia_execucao.md)
- [Guia de Migração & Onboarding](docs/migration_guide.md)
- [Ajuda & Infraestrutura](docs/ajuda_infra.md)
- [Troubleshooting & Diagnóstico](docs/troubleshooting.md)
- [Postmortem & Incidentes](docs/postmortem.md)
- [Política de Backup](docs/politica_backup.md)
- [Plano de Personalização](docs/plano_personalizacao.md)

---

&copy; **GPS Paraíba** - Todos os direitos reservados.

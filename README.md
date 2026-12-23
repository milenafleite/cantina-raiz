# Cantina Raiz — Sistema de Gestão de Cantina Escolar

**▶ Demo ao vivo:** https://carefree-inspiration-production-e8d4.up.railway.app

Sistema web completo para gerir a cantina do Colégio Raiz: produtos e estoque, vendas, saldo dos alunos, caixa diário e relatórios em Excel, com telas para administração, cardápio público, aluno e tablet do balcão.

## Funcionalidades

- **Produtos e estoque** — cadastro, edição, controle de estoque e exportação
- **Vendas** — registro de vendas, histórico, correção, troca de item e formas de pagamento
- **Alunos e saldo** — cadastro/importação de pessoas, extrato, recargas com confirmação e quitação
- **Caixa** — resumo do dia, fechamento, histórico e visão anual
- **Relatórios em Excel** — estoque, extrato por aluno, fechamento e relatório mensal (openpyxl)
- **Telas dedicadas** — cardápio público, página do aluno por matrícula e modo tablet para pedidos no balcão, com acesso por token/QR Code
- **API REST** — mais de 40 rotas JSON consumidas pelo frontend

## Tecnologias

- **Python + Flask** — backend e API
- **Flask-SQLAlchemy + PostgreSQL** — banco de dados
- **HTML, CSS e JavaScript** — frontend
- **openpyxl** — geração de planilhas Excel
- **Gunicorn + Render** — deploy em produção

## Como rodar localmente

```bash
pip install -r requirements.txt
python app.py
```

Variáveis de ambiente em produção: `SECRET_KEY` e a URL do banco de dados.

## Estrutura

```
├── app.py               # Backend Flask + API + banco de dados
├── requirements.txt
├── Procfile             # Comando para o Render
├── render.yaml
└── templates/
    ├── index.html       # Administração
    ├── cardapio.html    # Cardápio público
    ├── aluno.html       # Página do aluno
    └── tablet.html      # Balcão/tablet
```

Projeto desenvolvido por [Milena Leite](https://github.com/milenafleite).

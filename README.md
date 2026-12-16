# AdminSimples: cadastro de funcionários

Aplicação web em Flask com as quatro operações de um CRUD (criar, listar, editar e excluir) para funcionários de uma empresa. Cada funcionário tem nome, cargo, salário, CPF e data de contratação.

Foi um exercício para praticar rotas, formulários e templates no Flask. Os dados ficam numa lista em memória, então somem quando o servidor reinicia; o próximo passo natural seria trocar a lista por SQLite.

## Telas

| Rota | O que faz |
|---|---|
| `/` | menu inicial |
| `/list` | tabela com todos os funcionários |
| `/create` | formulário de cadastro |
| `/edit/<id>` | edição de um funcionário |
| `/delete/<id>` | exclusão (POST) |

## Estrutura

```
projGestaoEmpresas/
  app.py          rotas e lógica do CRUD
  models.py       classes Funcionario e SistemaCadastro (versão orientada a objetos, em andamento)
  templates/      páginas Jinja com Bootstrap
```

## Como executar

```bash
pip install -r requirements.txt
cd projGestaoEmpresas
python app.py
```

Depois é só abrir `http://127.0.0.1:5000`.

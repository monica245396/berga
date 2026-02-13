# Berga Control Pro (uso pessoal)

Versão melhorada do app web para controle de pequena empresa, com:

- Login local
- Dashboard financeiro (KPIs)
- Contas a pagar/receber
- Despesas
- Compras
- Vendas
- Comissões
- Vendedores
- Funcionários
- Exclusão de registros
- Exportação de dados para JSON

## Como ver o app

Opção 1 (mais recomendada):

```bash
cd /workspace/berga
python3 -m http.server 8000
```

Abra: `http://localhost:8000`

Opção 2:

- Abrir o arquivo `index.html` direto no navegador.

## Login padrão

- Usuário: `admin`
- Senha: `1234`

## Armazenamento

- Dados ficam no `localStorage`.
- Sessão de login fica no `sessionStorage`.

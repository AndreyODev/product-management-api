# Product Management API

API REST de gerenciamento de produtos (CRUD) construída com FastAPI e MongoDB, organizada em camadas (rotas, serviços, repositórios e schemas).

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Mensagem de boas-vindas da API |
| `POST` | `/produto` | Cria um produto |
| `GET` | `/produto` | Lista todos os produtos |
| `GET` | `/produto/{produto_id}` | Busca um produto pelo ID |
| `PUT` | `/produto/{produto_id}` | Atualiza um produto |
| `DELETE` | `/produto/{produto_id}` | Remove um produto |

Modelo do produto (corpo do `POST` e do `PUT`):

```json
{
  "nome": "Teclado",
  "preco": 99.9,
  "quantidade": 10
}
```

Erros (produto inexistente ou ID inválido) são retornados no corpo da resposta, por exemplo `{"erro": "Produto não encontrado"}`. O FastAPI também gera a documentação interativa em `/docs`.

## Estrutura

```text
app/
├── main.py                          # Instancia o FastAPI e registra o router
├── database/database.py             # Conexão MongoDB (banco loja_db, coleção produtos)
├── routes/product_router.py         # Rotas HTTP
├── schemas/product_schema.py        # Modelo Pydantic (nome, preco, quantidade)
├── services/product_service.py      # Regras e formatação das respostas
└── repositories/product_repository.py  # Acesso à coleção
```

## Requisitos

O repositório não possui arquivo de dependências. Pelos imports do código, são necessários:

- Python
- `fastapi`, `pydantic` e `pymongo` (o `bson` vem com o PyMongo)
- Um servidor ASGI para executar a aplicação (por exemplo, Uvicorn)
- Uma instância do MongoDB acessível em `mongodb://localhost:27017/`, endereço definido diretamente em `app/database/database.py`

## Como executar

Os imports são relativos à pasta `app/` (por exemplo, `from routes.product_router import router`), então o servidor deve ser iniciado de dentro dela. Exemplo com Uvicorn:

```bash
cd app
uvicorn main:app --reload
```

A API fica disponível em `http://127.0.0.1:8000`.

## Observações

- Não há testes automatizados nem arquivo de licença no repositório.

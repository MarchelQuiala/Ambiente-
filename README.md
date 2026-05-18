# 🛒 Sistema de Vendas — Diagramas UML em Mermaid

---

# 🎯 1. Diagrama de Caso de Uso

```mermaid
graph TD

A[Cliente] --> B[Consultar Produtos]
A --> C[Realizar Compra]
A --> D[Efetuar Pagamento]
A --> E[Acompanhar Pedido]

F[Vendedor] --> G[Realizar Login]
F --> H[Cadastrar Cliente]
F --> I[Registrar Venda]
F --> J[Emitir Fatura]

K[Administrador] --> L[Gerir Produtos]
K --> M[Gerir Estoque]
K --> N[Gerar Relatórios]
K --> O[Gerir Utilizadores]

P[Fornecedor] --> Q[Fornecer Produtos]
```

---

# 🔄 2. Diagrama de Actividade

```mermaid
flowchart TD

A[Início] --> B[Selecionar Produtos]
B --> C[Adicionar ao Carrinho]
C --> D[Confirmar Compra]

D --> E{Produto Disponível?}

E -- Sim --> F[Efetuar Pagamento]
E -- Não --> G[Exibir Produto Indisponível]

F --> H[Emitir Fatura]
H --> I[Atualizar Estoque]
I --> J[Finalizar Venda]

G --> K[Fim]
J --> K
```

---

# 🔁 3. Diagrama de Sequência

```mermaid
sequenceDiagram

actor Cliente
participant Sistema
participant Estoque
participant Pagamento
participant Fatura

Cliente->>Sistema: Selecionar Produtos
Sistema->>Estoque: Verificar Disponibilidade

Estoque-->>Sistema: Produto Disponível

Cliente->>Sistema: Confirmar Compra
Sistema->>Pagamento: Processar Pagamento

Pagamento-->>Sistema: Pagamento Aprovado

Sistema->>Fatura: Gerar Fatura
Fatura-->>Cliente: Enviar Fatura

Sistema->>Estoque: Atualizar Estoque
```

---

# 🏗️ 4. Diagrama de Classe

```mermaid
classDiagram

class Cliente {
    +int id
    +string nome
    +string telefone
    +realizarCompra()
}

class Produto {
    +int id
    +string nome
    +float preco
    +int estoque
}

class Venda {
    +int id
    +date data
    +float total
    +registrarVenda()
}

class Pagamento {
    +int id
    +string tipo
    +float valor
    +processarPagamento()
}

class Fatura {
    +int id
    +date emissao
    +gerarFatura()
}

Cliente --> Venda
Venda --> Produto
Venda --> Pagamento
Venda --> Fatura
```

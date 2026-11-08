# Internet, Intranet e Extranet

A **Internet** tem como objetivo a comunicação com o público, a **Intranet** serve à organização e à gestão interna da empresa, e a **Extranet** facilita o relacionamento e a troca de informações com parceiros externos.

```mermaid
flowchart LR
    subgraph INTERNET["Internet (público)"]
        C[Clientes]
    end
    subgraph INTRANET["Intranet (interna)"]
        A[Administrador]
        F[Funcionário]
    end
    subgraph EXTRANET["Extranet (parceiros)"]
        E[Entregador]
        P[Fornecedores e parceiros]
    end
    PLAT[(Plataforma Cereal e Vida)]
    C --> PLAT
    A --> PLAT
    F --> PLAT
    E --> PLAT
    P --> PLAT
```

## Internet

Ambiente público da plataforma, em que os clientes acessam os serviços da Cereal e Vida. Funcionalidades previstas:

- cadastro e login na plataforma;
- navegação entre produtos;
- realização de pedidos;
- aplicação de cupons;
- efetuação de pagamentos;
- acompanhamento de entrega;
- área de avaliação e feedback;
- consulta de históricos.

## Intranet

Serve exclusivamente ao ambiente interno da empresa, centralizando informações e apoiando a comunicação e a gestão de processos. É estruturada em módulos ligados às necessidades do negócio:

| Módulo | O que oferece |
|---|---|
| Controle de estoque | Cadastro de produtos por categoria, registro de lote/fornecedor e alertas de validade |
| Fichas técnicas | Consulta rápida sobre composição, indicações e contraindicações, padronizando o atendimento |
| Compras e fornecedores | Histórico de preços e prazos, facilitando a reposição de itens |
| Comunicação interna | Avisos sobre promoções, mudanças de fornecedores e escalas de trabalho |
| Treinamento | Material de apoio sobre manuseio, armazenamento e benefícios dos produtos |

## Extranet

Permite o compartilhamento controlado de dados e informações entre a empresa e fornecedores ou parceiros comerciais autorizados. Pode incluir:

- realização e consulta de pedidos para fornecedores;
- consulta e emissão de documentos, como comprovantes de pedidos e notas fiscais;
- criação de histórico documentado de transações com parceiros;
- visualização de histórico de pedidos e pagamentos;
- solicitação de cadastro (CNPJ).
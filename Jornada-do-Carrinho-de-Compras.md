### Jornada do Carrinho de Compras
```mermaid
graph TD
    A[Cliente] -->|Adiciona Item ao Carrinho| B[API de Comando]
    B -->|Valida Comando| C[Serviço de Comando]
    C -->|Gera Evento de Item Adicionado| D[Event Store]
    D -->|Publica Evento| E[Kafka]
    E -->|Replica Evento| F[Serviço de Leitura]
    F -->|Atualiza Base de Leitura| G[Base de Dados de Leitura]
    E -->|Replica Evento| H[Serviço de Escrita]
    H -->|Atualiza Base de Escrita| I[Base de Dados de Escrita]
    A -->|Remove Item do Carrinho| J[API de Comando]
    J -->|Valida Comando| K[Serviço de Comando]
    K -->|Gera Evento de Item Removido| D
    D -->|Publica Evento| E
    E -->|Replica Evento| F
    F -->|Atualiza Base de Leitura| G
    E -->|Replica Evento| H
    H -->|Atualiza Base de Escrita| I
    A -->|Finaliza Compra| L[API de Comando]
    L -->|Valida Comando| M[Serviço de Comando]
    M -->|Gera Evento de Compra Finalizada| D
    D -->|Publica Evento| E
    E -->|Replica Evento| F
    F -->|Atualiza Base de Leitura| G
    E -->|Replica Evento| H
    H -->|Atualiza Base de Escrita| I
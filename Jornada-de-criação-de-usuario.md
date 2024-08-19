### Jornada de Criação de Usuário

```mermaid
graph TD
    A[Cliente] -->|Envia Comando de Criação| B[API de Comando]
    B -->|Valida Comando| C[Serviço de Comando]
    C -->|Gera Evento de Criação| D[Event Store]
    D -->|Publica Evento| E[Kafka]
    E -->|Replica Evento| F[Serviço de Leitura]
    F -->|Atualiza Base de Leitura| G[Base de Dados de Leitura]
    E -->|Replica Evento| H[Serviço de Escrita]
    H -->|Atualiza Base de Escrita| I[Base de Dados de Escrita]
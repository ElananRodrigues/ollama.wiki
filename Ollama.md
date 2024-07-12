```mermaid
%%{init: {'theme':'dark'}}%%
graph LR;

subgraph Departments["`**Departments**`"]
    Devs[Devs]
    Comercial[Comercial]
    Success[Sucesso do cliente]
    Outros[Outros]
end

subgraph Consumers["`**Consumer applications**`"]
    Plataforma[Plataforma]
    Chat[Chat]
    Widget[Widget]
    WhatsApp[WhatsApp]
    Plataforma-->Flowise
    Chat-->Flowise
    Widget-->Flowise
    WhatsApp-->Flowise
    Devs-->Flowise
end

subgraph AWS_group["`**Infra AWS Monitoring**`"]
    Flowise[Flowise AI];
    Langfuse[Langfuse AI];
    Grafana[Grafana];
    Comercial-->WhatsApp
    Success-->WhatsApp
    Outros-->WhatsApp
    Devs-->Langfuse
    Devs-->Grafana
end

subgraph AWS_group_AI["`**AI**`"]
    OpenAI[OpenAI]
    Flowise-->OpenAI
end

subgraph AWS_group_container["`**Infra AWS Container**`"]
    DB_Redis[(Redis)]
    Flowise-->DB_Redis
end

subgraph AWS_group_RDS["`**Infra AWS RDS**`"]
    DB_Postgres[(Postgres)]
    DB_PGVector[(PGVector)]
    Langfuse-->DB_Postgres
    Langfuse-->DB_PGVector
    Flowise-->DB_PGVector
    Flowise-->DB_Postgres
end
```
# C4: покрытие и компоненты трассировки

Жёлтый — существующий контейнер, покрываемый трассировкой; красный — новый компонент и связи телеметрии. Серые линии — существующие или описанные логические взаимодействия, фактический путь Shop/CRM → MES подлежит проверке.

```mermaid
flowchart LR
    customer[Покупатель] --> shopui[Internet Shop<br/>Vue / Three.js]
    seller[Продавец] --> crmui[CRM UI<br/>Vue]
    partner[Партнёр API] --> mesapi
    operator[Оператор] --> mesui[MES UI<br/>React]
    shopui --> shopapi[Shop API<br/>Spring Boot]
    crmui --> crmapi[CRM API<br/>Spring Boot]
    mesui --> mesapi[MES API и расчёт<br/>C#]
    shopapi --> shopdb[(Shop DB<br/>PostgreSQL)]
    crmapi --> shopdb
    shopapi --> files[(3D files<br/>S3)]
    crmapi --> files
    mesapi --> files
    mesapi --> mesdb[(MES DB<br/>PostgreSQL)]
    crmapi <--> mq[(RabbitMQ)]
    mesapi <--> mq
    shopapi -. "путь заказа уточнить" .-> mesapi
    collector[OpenTelemetry Collector] --> jaeger[Jaeger: трассы и UI]
    support[Поддержка / разработчики] --> jaeger
    shopui -. OTLP через защищённый приёмник .-> collector
    crmui -. OTLP .-> collector
    mesui -. OTLP .-> collector
    shopapi -. OTLP .-> collector
    crmapi -. OTLP .-> collector
    mesapi -. OTLP .-> collector
    classDef covered fill:#fff2b2,stroke:#9b7600,color:#111
    classDef new fill:#ffd6d6,stroke:#d00000,color:#111
    class shopui,crmui,mesui,shopapi,crmapi,mesapi covered
    class collector,jaeger new
    linkStyle 16,17,18,19,20,21,22,23 stroke:#d00000,stroke-width:2px
```

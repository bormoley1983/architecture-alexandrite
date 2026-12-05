# C4: трассировка и автоматический мониторинг

Красный — компоненты трассировки; зелёный — дополнения мониторинга и их связи. Жёлтый — инструментируемые существующие контейнеры. Процессор span-метрик работает до выборки; сверка обращается к источникам истины через согласованные интерфейсы.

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
    collector --> spanmetrics[Процессор span-метрик]
    prometheus[Prometheus] --> spanmetrics
    reconcile[Сверка состояний заказов] --> shopapi
    reconcile --> crmapi
    reconcile --> mesapi
    prometheus --> reconcile
    prometheus --> alert[Alertmanager]
    alert --> support
    grafana[Grafana] --> prometheus
    support --> grafana
    classDef covered fill:#fff2b2,stroke:#9b7600,color:#111
    classDef trace fill:#ffd6d6,stroke:#d00000,color:#111
    classDef monitoring fill:#d9f5da,stroke:#168a25,color:#111
    class shopui,crmui,mesui,shopapi,crmapi,mesapi covered
    class collector,jaeger trace
    class spanmetrics,prometheus,reconcile,alert,grafana monitoring
    linkStyle 16,17,18,19,20,21,22,23 stroke:#d00000,stroke-width:2px
    linkStyle 24,25,26,27,28,29,30,31,32,33 stroke:#168a25,stroke-width:2px
```

# C4: источники и анализ журналов

Жёлтый — существующие системы, из которых собираются журналы; красный — компоненты и связи логирования; синий — существующие компоненты архитектуры и наблюдаемости. Наличие журналов managed-сервисов и способ экспорта необходимо подтвердить у поставщика. Схема показывает логические связи; развертывание агентов — на каждой соответствующей VM.

```mermaid
flowchart LR
    customer[Покупатель] --> shopui[Магазин UI]
    seller[Продавец] --> crmui[CRM UI]
    partner[Партнёр] --> mesapi
    operator[Оператор] --> mesui[MES UI]
    shopui --> shopapi[Shop API]
    crmui --> crmapi[CRM API]
    mesui --> mesapi[MES API / расчёт]
    shopapi --> shopdb[(Shop DB)]
    crmapi --> shopdb
    mesapi --> mesdb[(MES DB)]
    shopapi --> files[(3D storage)]
    crmapi --> files
    mesapi --> files
    crmapi <--> mq[(RabbitMQ)]
    mesapi <--> mq
    shopapi -. путь уточнить .-> mesapi
    collector[OTel Collector] --> jaeger[Jaeger]
    support[Поддержка / разработчики] --> jaeger
    agent[Filebeat на VM] --> logstash[Logstash: проверка и маскирование]
    cloud[Экспорт доступных managed-логов] --> logstash
    logstash --> elastic[(Elasticsearch)]
    kibana[Kibana] --> elastic
    support --> kibana
    shopapi -. JSON .-> agent
    crmapi -. JSON .-> agent
    mesapi -. JSON .-> agent
    mq -. операционные журналы .-> agent
    shopdb -. доступные журналы .-> cloud
    mesdb -. доступные журналы .-> cloud
    files -. доступные журналы .-> cloud
    shopui -. ошибки оформления через защищённый приёмник .-> logstash
    crmui -. ограниченные ошибки UI .-> logstash
    mesui -. ограниченные ошибки UI .-> logstash
    kibana -. trace ID .-> jaeger
    elastic -. состояние pipeline .-> prometheus[Prometheus / Alertmanager]
    prometheus -. уведомление .-> support
    classDef source fill:#fff2b2,stroke:#9b7600,color:#111
    classDef new fill:#ffd6d6,stroke:#d00000,color:#111
    class shopui,crmui,mesui,shopapi,crmapi,mesapi,shopdb,mesdb,files,mq source
    class agent,cloud,logstash,elastic,kibana new
    linkStyle 18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35 stroke:#d00000,stroke-width:2px
```

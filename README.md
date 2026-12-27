# KERNVIK MonitorBox

Учебная конфигурация развёртывания системы мониторинга доступности IT-инфраструктуры. Движок — [Uptime Kuma](https://github.com/louislam/uptime-kuma), лицензия MIT. Собственные компоненты KERNVIK разрабатываются отдельно.

## Foundation

Подготовил конфигурацию для лабораторного развёртывания Uptime Kuma в Docker Compose. Порт опубликован на loopback, а современные версии Docker Engine и изолированная VM обеспечивают необходимые границы учебного стенда. Собственный backend и Console не входят в этот публичный релиз; последующие эксперименты с метриками и резервированием Console описаны в Homelab. Это не готовый коммерческий продукт.

Требования: отдельный лабораторный Linux-хост, актуальный Docker Engine ≥ 28.0.0 и Compose v2 или новее. Для старых версий Engine известна [особенность L2-доступа к localhost-портам](https://docs.docker.com/engine/network/port-publishing/). Для лаборатории рекомендую 2 vCPU, 2 ГиБ RAM и 10 ГиБ свободного диска; реальные требования зависят от нагрузки и срока хранения истории.

Инструкции: [первый запуск](docs/SETUP.md), [архитектура и критерии приёмки](docs/ARCHITECTURE.md), [регламент разработки](DEVELOPMENT.md).

## Подтверждённые результаты и границы

| Результат | Подтверждение |
| --- | --- |
| Foundation, публичный pre-release | [v0.1.0 — 26.11.2026](https://github.com/kernvik/kernvik-monitoring/releases/tag/v0.1.0) |
| Развёртывание, HTTP-мониторинг, имитация отказа и сохранность истории | [Ручная приёмка 9/9 по отчёту](https://github.com/kernvik/kernvik-monitoring/pull/1#issuecomment-7196617281) |
| Автоматические проверки | [GitHub Actions](https://github.com/kernvik/kernvik-monitoring/actions) — валидность Compose, запуск, HTTP-доступность и очистка временного CI |
| Интеграция и резервирование собственной Console | [Homelab, работа 07](https://github.com/kernvik/kernvik-homelab/tree/main/07-integration) и [работа 08](https://github.com/kernvik/kernvik-homelab/tree/main/08-backup) — частичная лабораторная приёмка, не поставка закрытых компонентов |

HTTP-проверка CI допускает ответ перенаправления на первоначальную настройку, то есть проверяет доступность HTTP, а не вход, оповещения или восстановление данных. Новая независимая приёмка всей инфраструктуры не заявляется.

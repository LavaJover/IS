# Архитектура и UML-модели системы

## Архитектура (распределённая)

![Architecture](../diagrams/png/architecture.png)

Система делится на четыре крупных контура:

### Production-контур (real-time inference)
Основной контур, обрабатывающий каждый новый комментарий за < 500 мс. Развёрнут в Kubernetes с горизонтальным масштабированием. Состав:

- **API Gateway** — защита, rate-limit, JWT.
- **Comment Service (Go)** — приём комментариев, сохранение в PG, публикация в Kafka.
- **Inference-кластер**: Preprocess → ML Inference (Triton + GPU) → Decision Engine.
- **Action Service** — применяет решение (block/pass).
- **Review Service** — управляет очередью модератора.

### ML-контур (training + experiments)
Изолирован от production, работает на отдельном GPU-пуле, обращается к ClickHouse и S3 только на чтение. Состав:

- **Airflow** — оркестрация DAG'ов: ETL, retrain, eval.
- **Training Job** — запускается еженедельно, fine-tune BERT-tiny.
- **MLflow Registry** — реестр моделей с метриками и артефактами.
- **Eval / Shadow** — оценка новой модели на holdout и в shadow-режиме.

### Хранилища (распределённые)
Polyglot persistence — каждый класс данных в подходящем хранилище. См. [02_data_structure.md](02_data_structure.md).

### Наблюдаемость
- **Prometheus + Grafana** — латенси, RPS, GPU utilization.
- **Evidently** — дрейф признаков и метрик ML.
- **Sentry / Loki** — ошибки и логи.

### Ключевая особенность: feedback-loop
Решения модераторов из Review Service записываются в Label Studio → попадают в Training Pipeline → новая модель регистрируется в MLflow → автоматический canary-deploy в ML Inference. Это превращает работу модераторов в инвестицию в улучшение системы.

---

## UML диаграмма компонентов (структурная)

![UML Components](../diagrams/png/uml_components.png)

Диаграмма показывает декомпозицию системы на компоненты со стереотипом «component» и их публичные интерфейсы.

### Группировка компонентов

| Группа | Компоненты | Цвет |
|---|---|---|
| Сервисы приложений (CRUD, REST) | Comment API, Action Service, Review Service | синий |
| ML-компоненты inference | Preprocess, ML Inference, Decision Engine | зелёный |
| ML-компоненты training/governance | Training Pipeline, Drift Monitor, Model Registry | фиолетовый |
| Хранилища | PostgreSQL, Kafka, ClickHouse, Qdrant, S3 | цилиндры |

### Ключевые зависимости

- `Comment API → Kafka` (produce) — приём комментария асинхронно отделяется от его обработки.
- `Kafka → Preprocess → ML Inference → Decision Engine` — основной inference-конвейер.
- `Decision Engine → Kafka` (predictions) — результаты публикуются обратно в шину.
- `Training Pipeline → Model Registry → ML Inference` — путь новой модели в production.
- `Drift Monitor →(trigger)→ Training Pipeline` — автоматический triggered retrain при просадке метрик.

---

## UML диаграмма последовательности (поведенческая)

![UML Sequence](../diagrams/png/uml_sequence.png)

Сценарий: пользователь публикует комментарий, система обрабатывает, при необходимости — модератор подтверждает.

### Этапы

1. **Синхронный приём (шаги 1–4, < 200 мс)**: Пользователь шлёт POST → API сохраняет в PG со статусом PENDING → публикует в Kafka → возвращает 202 Accepted. Пользователь не ждёт работы модели.
2. **Асинхронный inference-конвейер (шаги 5–12, par-блок)**:
   - Kafka доставляет комментарий в Preprocess.
   - Preprocess: detect_lang, tokenize, отсев очевидного спама.
   - ML Inference: forward pass через BERT-tiny на GPU (~30–80 мс), получение scores и эмбеддинга.
   - Decision Engine: apply_thresholds, check_user_trust в Redis.
3. **Развилка (alt-блок, шаги 11a/11b)**:
   - Если score вне диапазона 0,10–0,95 → autoblock или autopass.
   - Если в диапазоне 0,10–0,95 → enqueue в Review Service.
4. **Логирование (шаг 12)**: предсказание пишется в ClickHouse.
5. **Опциональная ручная проверка (opt-блок, шаги 13–15)**:
   - Review Service назначает комментарий модератору.
   - Модератор отправляет решение.
   - PG обновляется + INSERT HumanLabel.
   - HumanLabel позже попадает в обучающий датасет (раз в сутки/неделю).

### Что отражает диаграмма

- **Асинхронный пайплайн** — комментарий не «висит» в ожидании ML, пользователь сразу получает ответ.
- **Two-stage decision** — сначала автомат, потом (опционально) человек. Это фундаментальная архитектурная развилка кейса.
- **Feedback-loop** через HumanLabel — ключевой механизм улучшения качества.
- **Время на каждом этапе** — обозначены характерные SLA (< 200 мс синхронный приём, ~30–80 мс ML inference, < 30 мин review).

# Audio Ingest Service

Go-сервис DictAI принимает аудиозаписи через HTTP, сохраняет их в MinIO и передаёт сервису распознавания речи по gRPC.

## Как проходит загрузка

1. Клиент отправляет WAV на `POST /ingest/v2/audio/upload`. Для анонимной загрузки предусмотрен отдельный маршрут.
2. Сервис проверяет формат файла и права доступа. Задача обработки, разрешение на чтение и событие outbox записываются в одной транзакции PostgreSQL.
3. Воркер запрашивает запись через `GetAudio`. Сервис передаёт данные блоками по 64 КиБ и прерывает поток при отзыве разрешения.

[Контракт gRPC](contracts/audio/audio.proto) · [Проверка отзыва доступа](services/audio-ingest-service/internal/presentation/grpcserver/revocation_test.go) · [Тесты повторной загрузки](services/audio-ingest-service/internal/infrastructure/db/upload_v2_test.go)

## Запуск

Для работы нужны PostgreSQL, MinIO, сервис рабочих пространств DictAI и сертификаты mTLS. Загрузка V2 включается через `AUDIO_INGEST_V2_ENABLED=true`. Список переменных окружения приведён в [конфигурации](services/audio-ingest-service/internal/config/config.go).

```sh
docker build --build-context audio_contracts=contracts/audio \
  --build-context identity_contracts=contracts/identity \
  --build-context speech_contracts=contracts/speech \
  -t audio-ingest-service services/audio-ingest-service
```

## Сборка и тесты

В репозитории сохранены пути из DictAI, общие контракты и SQL-миграции. Для сборки нужен Go 1.25.4 или новее.

```sh
cd services/audio-ingest-service
go build ./...
go test ./...
```

Для тестов с PostgreSQL задайте `DICTAI_TEST_DATABASE_URL` для отдельной тестовой базы. Проверки с внешними зависимостями могут пропускаться без соответствующей настройки.

[Исходный проект DictAI](https://github.com/DictAI/Microservices)

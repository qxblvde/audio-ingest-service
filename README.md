# Audio Ingest Service

Go-сервис DictAI принимает аудиозаписи через HTTP, сохраняет их в MinIO и передаёт сервису распознавания речи по gRPC.

## Запуск

Для работы нужны PostgreSQL, MinIO, сервис рабочих пространств DictAI и сертификаты mTLS. Загрузка V2 включается через `AUDIO_INGEST_V2_ENABLED=true`.

```sh
docker build --build-context audio_contracts=contracts/audio \
  --build-context identity_contracts=contracts/identity \
  --build-context speech_contracts=contracts/speech \
  -t audio-ingest-service services/audio-ingest-service
```

## Сборка и тесты

Для сборки нужен Go 1.25.4 или новее.

```sh
cd services/audio-ingest-service
go build ./...
go test ./...
```

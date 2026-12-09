# syspulse

Учебный CLI-инструмент: читает `/proc` и выводит снимок состояния системы
(uptime, load average, память, число CPU и горутин).

Собирается статически (`CGO_ENABLED=0`, `GOOS=linux`, `GOARCH=amd64`),
упаковывается в `.deb` и публикуется в hosted APT-репозиторий Nexus 3.

## Сборка вручную

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o dist/syspulse .
```

## CI/CD

Workflow `.github/workflows/publish-deb.yml` при push в ветку `release`
(или ручном запуске) выполняет полный цикл:

1. **Build** — сборка статического бинарника под linux/amd64.
2. **Package** — сборка `.deb` через `dpkg-deb`; версия берётся из `main.go`.
3. **Publish** — загрузка `.deb` в Nexus hosted APT через REST apt-deploy.
4. **Verify** — установка пакета через `apt-get install syspulse` в чистом
   контейнере `ubuntu:22.04` и запуск `syspulse --version`.

Пайплайн выполняется на self-hosted раннере (`runs-on: self-hosted`).
Учётные данные Nexus передаются через GitHub Secrets: `NEXUS_HOST`,
`NEXUS_USER`, `NEXUS_PASSWORD`.

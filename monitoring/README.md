# Мониторинг учебной VM

Стек Docker Compose собирает метрики учебной VM и контейнеров. Prometheus опрашивает Node Exporter, cAdvisor и собственный endpoint. Grafana использует источник данных `prometheus-lab`, который создаётся из `datasources.yml`.

## Запуск на VM

Нужны rootful Docker с каталогом `/var/lib/docker`, Docker Compose V2 и свободные порты 3000, 9090, 9100, 18080. Используйте выделенную учебную VM. cAdvisor запускается с привилегиями и доступом к ресурсам хоста.

```bash
cd monitoring
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

## Доступ и дашборд

Откройте SSH-туннель с управляющей машины. Замените `VM_HOST` адресом своей VM или её SSH-псевдонимом.

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:19090:127.0.0.1:9090 \
  -L 127.0.0.1:13000:127.0.0.1:3000 devops@VM_HOST
```

Prometheus доступен по адресу `http://127.0.0.1:19090/targets`, Grafana — по адресу `http://127.0.0.1:13000`. Интерфейсы на VM слушают только loopback. Установите уникальный пароль при первом входе в Grafana, затем импортируйте `dashboard.json` через меню Dashboards. Если Grafana попросит выбрать источник, укажите Prometheus с UID `prometheus-lab`.

## Остановка и хранение

Выполните `sudo docker compose down` и закройте туннель. Именованные тома сохраняют метрики Prometheus, дашборды и настройки Grafana. Команда `down -v` удаляет тома. JSON содержит настройки дашборда и запросы PromQL.

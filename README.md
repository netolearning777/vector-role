# vector-role

Ansible-роль для установки агента сбора логов **Vector** (из `.deb`-пакета) и его настройки для отправки системных логов в **ClickHouse**.

## Требования

* Ansible версии `2.14` и выше.
* Целевые хосты: Debian / Ubuntu (`amd64`).
* Доступ в интернет на целевом хосте для загрузки пакета с GitHub Releases.
* Запущенный сервер ClickHouse, доступный по HTTP-протоколу.

## Переменные роли

### Переменные по умолчанию (`defaults/main.yml`)

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `vector_version` | `"0.34.1"` | Версия Vector для установки. |
| `vector_config_dir` | `"/etc/vector"` | Директория хранения конфигурации `vector.yaml`. |
| `vector_data_dir` | `"/var/lib/vector"` | Директория для хранения данных и буферов Vector. |
| `vector_source_type` | `"file"` | Тип источника данных (`sources.in.type`). |
| `vector_sink_type` | `"clickhouse"` | Тип приёмника данных (`sinks.out.type`). |
| `vector_clickhouse_endpoint` | `"http://localhost:8123"` | HTTP-эндпоинт сервера ClickHouse. |
| `vector_clickhouse_database` | `"logs"` | Имя базы данных в ClickHouse. |
| `vector_clickhouse_table` | `"access_logs"` | Имя таблицы в ClickHouse. |

### Внутренние переменные (`vars/main.yml`)

| Переменная | Значение | Описание |
| :--- | :--- | :--- |
| `vector_package_name` | `"vector_{{ vector_version }}-1_amd64.deb"` | Имя загружаемого `.deb`-пакета. |
| `vector_download_url` | `"https://github.com{{ vector_version }}/vector_{{ vector_version }}-1_amd64.deb"` | URL для скачивания пакета. |
| `vector_service_name` | `"vector"` | Имя systemd-сервиса. |

## Зависимости

Зависимости от других ролей отсутствуют.

## Пример использования

```yaml
---
- name: Install and configure Vector
  hosts: vector
  become: true
  vars:
    vector_clickhouse_endpoint: "http://10.0.1.15:8123"
    vector_clickhouse_database: "logs"
    vector_clickhouse_table: "access_logs"
  roles:
    - vector-role
```

## Лицензия

MIT


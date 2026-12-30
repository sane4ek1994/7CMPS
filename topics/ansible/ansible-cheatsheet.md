---
title: Шпаргалка по Ansible
author: sane4ek1994
topic: ansible
date: 2026-12-23
kind: notes
tags: [ansible, inventory, playbook, roles, jinja2, vault]
description: Inventory, модули, playbook, роли, переменные, Vault и проверка идемпотентности.
---

Веб-конспект по материалу от 23 декабря: основные понятия Ansible, команды и примеры для повторения.

**[Ansible на схемах: 12 иллюстраций и практические примеры](./ansible-visual-guide.md)** — визуальный разбор inventory, идемпотентности, шаблонов, handlers и Vault.

## Как работает Ansible

Ansible описывает целевое состояние систем в YAML и применяет изменения с управляющей машины (control node). На Linux обычно используется SSH, на Windows — WinRM или PSRP. Постоянный агент на целевых хостах не нужен; большинству модулей на Linux нужен Python, но у `raw` и некоторых других модулей требования отличаются.

1. Control node читает inventory и playbook, определяет хосты и переменные.
2. Устанавливает соединение с хостом и запускает необходимые модули.
3. Получает результат задачи: `ok`, `changed`, `failed`, `unreachable` или `skipped`.
4. Удаляет временные файлы, если они использовались.

Обычный режим — push; существует и pull-режим (`ansible-pull`).

| Термин | Что означает |
| --- | --- |
| Inventory | Хосты, группы и переменные подключения |
| Playbook / play / task | Список plays; play связывает хосты с задачами; task вызывает модуль |
| Module | Конкретное действие, например установка пакета |
| Role / collection | Переиспользуемая структура задач / пакет ролей, модулей и плагинов |
| Handler | Задача, уведомляемая через `notify` после изменения |
| Facts / register | Сведения о хосте / сохранённый результат задачи |
| Variable / template | Параметр / шаблон Jinja2 |
| Vault / become | Шифрование секретов / повышение привилегий |
| Tag / Galaxy | Выборочный запуск / каталог контента и CLI |
| AWX / AAP | Веб-управление автоматизацией; открытый проект и коммерческая платформа Red Hat |

## Inventory

Статический INI или YAML; динамический inventory получает состав хостов из внешней системы через плагин.

```ini
[web]
web1.example.com
web2.example.com ansible_port=2222

[db]
db1.example.com ansible_user=postgres

[prod:children]
web
db

[prod:vars]
env=production
```

```yaml
all:
  children:
    prod:
      children:
        web:
          hosts:
            web1.example.com:
            web2.example.com:
              ansible_port: 2222
        db:
          hosts:
            db1.example.com:
              ansible_user: postgres
      vars:
        env: production
```

Группы `all` и `ungrouped` существуют всегда. Переменные групп и хостов удобно хранить в `group_vars/` и `host_vars/`.

| Переменная | Назначение |
| --- | --- |
| `ansible_host` | Адрес для подключения |
| `ansible_user`, `ansible_port` | Пользователь и порт |
| `ansible_ssh_private_key_file` | Путь к приватному SSH-ключу |
| `ansible_become` | Повышение привилегий |
| `ansible_python_interpreter` | Интерпретатор Python |
| `ansible_connection` | Тип подключения |

## Ad-hoc команды и CLI

На тестовом inventory:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
ansible web -m ansible.builtin.command -a "uptime"
ansible web -m ansible.builtin.apt -a "name=nginx state=present" -b
ansible web -m ansible.builtin.service -a "name=nginx state=restarted" -b
ansible db -m ansible.builtin.copy -a "src=./a.conf dest=/etc/a.conf mode=0644" -b
ansible web1.example.com -m ansible.builtin.setup
ansible-inventory -i inventory.ini --graph
ansible-doc ansible.builtin.apt
ansible-config dump --only-changed
```

Если inventory не указан в команде, используется настроенный inventory. Основные флаги: `-i` inventory, `-m` модуль, `-a` аргументы, `-b` become, `-u` пользователь, `-K` пароль become, `-k` пароль SSH, `-l` ограничение хостов, `-f` forks, `-v` … `-vvvv` подробность.

`ansible-playbook` запускает playbook; `ansible-galaxy` устанавливает роли и коллекции; `ansible-vault` работает с секретами; `ansible-lint` проверяет практики (отдельная установка).

## Playbook

```yaml
---
- name: Настроить веб-серверы
  hosts: web
  become: true
  vars:
    http_port: 80
  tasks:
    - name: Установить nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
    - name: Разместить конфигурацию
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: "0644"
        validate: "nginx -t -c %s"
      notify: Перезапустить nginx
    - name: Запустить сервис
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
  handlers:
    - name: Перезапустить nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Поля play: `hosts`, `become` / `become_user`, `vars` / `vars_files`, `gather_facts`, `pre_tasks`, `roles`, `tasks`, `post_tasks`, `handlers`, `serial`, `strategy`. При стратегии `linear` задачи идут по порядку в рамках группы хостов; `free` позволяет хостам продвигаться независимо.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible-playbook -i inventory.ini site.yml --check --diff -l staging
ansible-playbook -i inventory.ini site.yml -l web1.example.com -t nginx
ansible-playbook -i inventory.ini site.yml -e "http_port=8080"
```

## Частые модули

| Область | Модули |
| --- | --- |
| Пакеты | `apt`, `dnf`, `package`, `pip` |
| Сервисы | `service`, `systemd_service` |
| Файлы | `copy`, `file`, `template`, `fetch`, `ansible.posix.synchronize` |
| Правки | `lineinfile`, `blockinfile`, `replace` |
| Команды | `command`, `shell`, `script`, `raw` |
| Пользователи | `user`, `group`, `ansible.posix.authorized_key` |
| Сеть | `get_url`, `uri`, `wait_for` |
| Git, архивы, cron | `git`, `unarchive`, `cron` |
| Docker | `community.docker.docker_container`, `community.docker.docker_image` |
| Управление и отладка | `debug`, `assert`, `fail`, `set_fact`, `include_tasks`, `import_tasks`, `include_role`, `meta`, `ping`, `setup`, `stat` |

Предпочитайте полные имена модулей (FQCN). `command` не проходит через shell, поэтому пайпы и перенаправления не работают; `shell` запускает оболочку. Для изменения состояния лучше специализированный модуль. `creates` и `removes` могут предотвратить повторное выполнение команды; `changed_when` меняет отчёт о результате, но само по себе не предотвращает повторный побочный эффект. `copy` копирует файл; `template` подставляет переменные. `include_*` динамические, `import_*` статические.

## Переменные, facts и register

Упрощённый порядок приоритетов от низших к высшим:

1. Defaults роли.
2. Групповые и хостовые переменные inventory, `group_vars` и `host_vars` (более конкретные выигрывают).
3. Facts и сохранённые facts из кэша.
4. Переменные play и файлы переменных; vars роли.
5. Переменные block/task; затем `include_vars`, `register` и текущий `set_fact`.
6. Параметры роли и include; extra vars (`-e`) имеют высший приоритет.

Полная таблица: [Variable precedence](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence).

```yaml
- name: Проверить файл
  ansible.builtin.stat:
    path: /etc/nginx/nginx.conf
  register: nginx_conf

- name: Проверить результат
  ansible.builtin.debug:
    msg: "Файл существует"
  when: nginx_conf.stat.exists

- name: Определить окружение
  ansible.builtin.set_fact:
    app_env: "{{ 'prod' if inventory_hostname in groups.get('prod', []) else 'dev' }}"
```

Магические переменные: `inventory_hostname`, `groups`, `hostvars`, `group_names`, `playbook_dir`, `ansible_facts`. Facts по умолчанию собираются в начале play; при необходимости задайте `gather_facts: false`. Если YAML-значение начинается с выражения Jinja2, заключайте его в кавычки.

## Условия, циклы, handlers и ошибки

```yaml
- name: Установить nginx на Debian
  ansible.builtin.apt:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == "Debian"

- name: Создать пользователей
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    append: true
  loop:
    - { name: alice, groups: dev }
    - { name: bob, groups: ops }

- name: Выполнить операцию с обработкой ошибки
  block:
    - name: Миграция
      ansible.builtin.command: /opt/migrate.sh
  rescue:
    - name: Вызвать предусмотренный откат
      ansible.builtin.command: /opt/rollback.sh
  always:
    - name: Сообщить о завершении
      ansible.builtin.debug:
        msg: "Готово"
```

Пример предполагает, что скрипты существуют, а группы пользователей созданы заранее. `rescue` не обеспечивает автоматическую транзакционность или откат.

- `when` — условие; `loop` и `loop_control` — повтор задачи.
- `notify` — отложенный handler при `changed`; `meta: flush_handlers` запускает ожидающие уведомления в этот момент.
- `tags` — выбор через `-t` и `--skip-tags`.
- `failed_when`, `changed_when`, `ignore_errors` — управление результатом и обработкой ошибок.
- `delegate_to` — выполнить на другом хосте; `run_once` — один раз на текущую партию при `serial`.
- `until`, `retries`, `delay` — повтор до условия.
- `any_errors_fatal`, `max_fail_percentage` — критерии остановки.

Handlers объединяют повторные уведомления и запускаются в предусмотренных точках play. После сбоя задачи handler на этом хосте может быть пропущен; `force_handlers: true` меняет это поведение, но не гарантирует запуск на недоступном хосте.

## Роли, коллекции и Galaxy

```text
roles/nginx/
├── tasks/main.yml
├── handlers/main.yml
├── defaults/main.yml
├── vars/main.yml
├── templates/
├── files/
├── meta/main.yml
└── README.md
```

```yaml
- hosts: web
  roles:
    - nginx
    - { role: app, app_port: 8080 }
```

```bash
ansible-galaxy role init nginx
ansible-galaxy collection install community.general
ansible-galaxy role install geerlingguy.nginx
ansible-galaxy install -r requirements.yml
```

```yaml
collections:
  - name: community.general
  - name: ansible.posix
roles:
  - name: geerlingguy.nginx
```

В рабочем проекте фиксируйте проверенные версии зависимостей. Динамическое подключение роли — `include_role`, статическое — `import_role`.

## Jinja2

Переменные записываются в двойных фигурных скобках, управляющие конструкции — в блоках `{% ... %}`.

```jinja
upstream app {
{% for backend in backends %}
    server {{ backend.host }}:{{ backend.port }};
{% endfor %}
}
server {
    listen {{ http_port | default(80) }};
    server_name {{ inventory_hostname }};
    location / {
        proxy_pass http://app;
    }
}
```

Это фрагмент для HTTP-контекста nginx, а не полный `nginx.conf` из предыдущего playbook.

Фильтры: `default`, `upper`, `lower`, `join`, `length`, `bool`, `int`, `string`, `to_json`, `to_nice_yaml`, `regex_replace`, `map`, `select`, `reject`, `unique`, `sort`, `flatten`, `combine`, `ansible.utils.ipaddr`, `password_hash`, `b64encode` и `b64decode`. Base64 не шифрует секреты. Тесты: `is defined`, `is none`, `is match`, `is version`, `is success`, `is changed`, `is failed`.

## Vault

Ansible Vault шифрует файлы или отдельные значения в состоянии хранения. Не печатайте реальные секреты в командах, логах или историях терминала.

```bash
ansible-vault create group_vars/prod/vault.yml
ansible-vault edit group_vars/prod/vault.yml
ansible-vault view group_vars/prod/vault.yml
ansible-vault encrypt secrets.yml
ansible-vault decrypt secrets.yml
ansible-vault rekey secrets.yml
ansible-vault encrypt_string --stdin-name db_password
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-id prod@prompt
```

Пароль Vault не коммитить; ограничивать права файла (например, `chmod 600`). Для чувствительных задач использовать `no_log: true`, не выводить секреты через debug/diff. В CI можно использовать согласованное хранилище секретов и lookup-плагины.

## Идемпотентность и проверки

- Повторить playbook на неизменном тестовом окружении: для задач управления состоянием ожидаем `changed=0`.
- `--syntax-check`, `--list-hosts`, `--list-tasks`, `--list-tags` помогают проверить выбор и синтаксис.
- `--check` симулирует изменения там, где модуль это поддерживает; задача с `check_mode: false` может выполниться реально. `--diff` может раскрыть секреты.
- `--start-at-task "имя"`, `--step`, `-vvv`, `ansible-lint`, `ansible-inventory --graph` помогают отлаживать.
- Перед production проверяйте конфигурацию на стенде. Для rolling update используйте `serial`, а для больших парков регулируйте forks и сбор facts.

```ini
[defaults]
inventory = ./inventory.ini
remote_user = deploy
host_key_checking = True
forks = 20

[privilege_escalation]
become = True

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

Оставляйте проверку SSH host keys включённой; заранее настройте доверенные ключи хостов. Используйте `become` только там, где нужны права.

### Исключения из идемпотентности: shell, Bash и script

**Частый вопрос на собеседовании:** почему повторный запуск playbook показывает `changed`, даже если состояние сервера уже нужное?

Модули управления состоянием (`apt` с `state: present`, `template`, `lineinfile`) проверяют текущее состояние и меняют его только при необходимости. А `ansible.builtin.shell`, `ansible.builtin.command` и `ansible.builtin.script` выполняют произвольную команду или скрипт. Ansible не знает, что именно они изменили, поэтому при обычном успешном выполнении без дополнительных условий задача по умолчанию сообщает `changed: true`, даже если команда ничего не поменяла.

- `shell` выполняет команду через `/bin/sh` по умолчанию; для синтаксиса Bash указывают `executable: /bin/bash` (Bash должен быть установлен на целевом хосте).
- `command` запускает программу без оболочки: можно явно вызвать `/bin/bash /opt/app/init.sh`, но сам факт запуска через Bash не обеспечивает идемпотентность.
- `script` передаёт локальный скрипт на целевой хост и запускает его там.

**Пример неидемпотентной задачи:**

```yaml
- name: Добавить настройку через Bash
  ansible.builtin.shell: printf '%s\n' 'enabled=true' >> /tmp/ansible-demo.conf
  args:
    executable: /bin/bash
```

Каждый запуск дописывает ещё одну строку и возвращает `changed`. Если заменить `>>` на `>`, содержимое может оставаться одинаковым, но без проверки задача всё равно будет сообщать `changed`. Идемпотентность самой операции и отчёт Ansible о её изменениях — разные вещи.

**Как исправить:**

1. Использовать специализированный модуль вместо команды (альтернатива предыдущему примеру на чистом тестовом файле):

   ```yaml
   - name: Обеспечить наличие настройки
     ansible.builtin.lineinfile:
       path: /tmp/ansible-demo.conf
       line: enabled=true
       create: true
       mode: "0644"
   ```

   При первом запуске нужная строка появляется (`changed`), при повторном без других изменений результат `ok`.

2. Если без скрипта не обойтись, проверять предусловие через `creates`, `removes` либо `stat` + `when`:

   ```yaml
   - name: Выполнить инициализацию один раз
     ansible.builtin.command: /bin/bash /opt/app/init.sh
     args:
       creates: /opt/app/.initialized
   ```

   Скрипт должен создавать файл-маркер только после успешной инициализации; при наличии файла Ansible не запускает команду снова. `removes`, напротив, разрешает выполнение только пока указанный путь существует. Такие проверки подходят лишь тогда, когда наличие файла действительно отражает нужное состояние.

3. Управлять отчётом с помощью `changed_when`. Для настоящей операции чтения допустимо:

   ```yaml
   - name: Узнать версию ядра
     ansible.builtin.command: uname -r
     changed_when: false
   ```

   Для изменяющего скрипта можно регистрировать результат (`register`) и вычислять `changed_when` по достоверному признаку реального изменения, например по специально предусмотренной строке `CHANGED` в выводе скрипта. Это влияет и на запуск handlers через `notify`. Не ставьте `changed_when: false` только ради зелёного отчёта: команда продолжит выполняться и может менять данные при каждом запуске.

**Другие исключения:** `service` с `state: restarted` или `reloaded` выполняет действие при каждом запуске; для поддержания запущенного сервиса используйте `state: started`, а перезапуск или reload привязывайте к реальному изменению конфигурации через handler. Для произвольных команд `--check` поддерживается лишь частично; проверка `creates`/`removes` не заменяет тест повторного запуска.

> **Ответ на собеседовании:** Ansible стремится к идемпотентности, но не гарантирует её для произвольных shell/Bash-скриптов. При выполнении `shell`, `command` или `script` задача по умолчанию отмечается как `changed`. Чтобы добиться идемпотентности, я предпочитаю декларативные модули, а для скриптов проверяю состояние до изменения и корректно определяю `changed_when`. Проверяю повторным прогоном и фактическим состоянием системы, а не только счётчиком `changed=0`.

Подробнее: [shell](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/shell_module.html), [command](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html), [script](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/script_module.html), [changed_when](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_error_handling.html#defining-changed).

## Документация

- [Inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)
- [Playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/)
- [Установка коллекций](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html)
- [Check mode и diff mode](https://docs.ansible.com/projects/ansible/latest/playbooks_checkmode.html)

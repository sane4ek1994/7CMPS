---
title: "Ansible на схемах: от inventory до идемпотентности"
author: sane4ek1994
topic: ansible
date: 2026-12-30
kind: notes
tags: [ansible, inventory, playbook, shell, idempotency, handlers, vault, jinja2]
description: 12 полноразмерных схем и практические пояснения по настройке двух веб-серверов, повторным запускам и безопасной выкладке.
---

Иллюстрированный практикум: почему ручная правка приводит к дрейфу конфигурации, как Ansible выбирает хосты, откуда берутся переменные и почему повторный запуск может показывать `changed`. Для команд и определений есть [основная шпаргалка](./ansible-cheatsheet.md).

Схемы предоставлены владельцем сайта для публикации и сохранены целиком, без кадрирования. Автор исходных иллюстраций не указан. Лицензия CC BY-SA 4.0 сайта не распространяется на сами исходные PNG; пояснения к ним написаны отдельно. Числа и имена на схемах — примеры учебного окружения, а не значения для production.

## 1. Зачем управлять состоянием

![Дрейф конфигурации: два сервера одной роли имеют разные лимиты и версии витрины](./assets/visual-guide/ans-drift.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-drift.png)

Различие между городами допустимо, если оно описано в inventory. Если же настройка одного сервера изменилась вручную и нигде не зафиксирована, появляется дрейф. Храним ожидаемое состояние в Git, а не в памяти администратора.

![Скрипт с дописыванием строки создаёт дубли; lineinfile поддерживает целевое состояние](./assets/visual-guide/ans-skript-sostoyanie.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-skript-sostoyanie.png)

Операция `echo ... >> file` каждый раз дописывает строку. `lineinfile` обеспечивает наличие строки; если она уже присутствует, повторная запись не нужна. Если дубли уже существуют, их удаление — отдельная задача. Подробнее про исключения см. в разделе идемпотентности основной шпаргалки.

## 2. Путь команды и inventory

![Control node читает конфигурацию и inventory, подключается по SSH и получает результат](./assets/visual-guide/ans-put-komandy.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-put-komandy.png)

На этом стенде прямой вход root запрещён: Ansible подключается обычным пользователем, а повышает права только при необходимости. `become: true` обычно использует sudo для запуска задачи от root, но метод и пользователь настраиваются. Большинству модулей на Linux нужен Python, постоянного агента нет.

![Группа all включает группу web, состоящую из msk и spb; ungrouped пустая](./assets/visual-guide/ans-inventory-gruppy.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-inventory-gruppy.png)

Дочерние группы наследуют переменные родительских групп; один хост может входить в несколько групп. Проверьте состав через `ansible-inventory --graph`.

![Сравнение command без оболочки и shell с перенаправлением и пайпами](./assets/visual-guide/ans-command-shell.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-command-shell.png)

`command` не обрабатывает конвейеры, перенаправления и шаблоны через оболочку. Нюанс: начиная с ansible-core 2.16 он может раскрывать переменные окружения (например, `$HOME`) сам; это не равнозначно выполнению shell. `shell` по умолчанию использует /bin/sh, для Bash нужен явный `executable`. Если нужны пайпы, учитывайте ошибки всех частей конвейера (в Bash для этого есть `set -o pipefail`).

## 3. Из чего состоит playbook

![Playbook содержит play с hosts, become и последовательностью tasks](./assets/visual-guide/ans-struktura-pleybuka.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-struktura-pleybuka.png)

Установку пакетов, пользователей и каталогов удобно выделить в роль common, а настройку Nginx — в роль nginx. Порядок ролей важен, если nginx требует пользователя deploy, создаваемого common.

![Пример первого запуска, повторного запуска с changed=0 и исправления дрейфа](./assets/visual-guide/ans-dva-zapuska.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-dva-zapuska.png)

Первый прогон может изменить хосты, второй на неизменном окружении ожидаемо покажет `changed=0` для декларативных задач. После ручной правки третий прогон должен восстановить необходимое состояние. Счётчик `ok` в PLAY RECAP включает успешные задачи, в том числе `changed`; `skipped` означает, что задача пропущена (не только из-за `when`). Проверяйте и фактическое состояние системы.

## 4. Переменные, facts и шаблоны

![Упрощённый приоритет: defaults роли, group_vars, host_vars, vars play, extra vars](./assets/visual-guide/ans-prioritet-peremennyh.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-prioritet-peremennyh.png)

На схеме общий лимит 10 МБ переопределён для Петербурга значением 50 МБ. Это упрощённый порядок; полная таблица есть в [документации Ansible](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence). Для opt-in параметра, например `promo_enabled: false`, используйте `defaults/main.yml`, чтобы inventory мог переопределить значение.

![Один Jinja2-шаблон рендерится с разными переменными для Москвы и Петербурга](./assets/visual-guide/ans-shablon-dva-goroda.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-shablon-dva-goroda.png)

Шаблон задаёт структуру файла; переменные inventory — различия городов, facts — свойства конкретного хоста. Имена `ansible_hostname` и `ansible_memtotal_mb` на схеме относятся к внедрённым facts. При отключённом INJECT_FACTS_AS_VARS обращайтесь к `ansible_facts['hostname']` и `ansible_facts['memtotal_mb']`.

## 5. Handlers и секреты

![Изменившаяся конфигурация уведомляет handler; неизменная не вызывает его](./assets/visual-guide/ans-handlers.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-handlers.png)

Handler для Nginx лучше запускать по `notify` только после изменения конфигурации, а саму конфигурацию валидировать перед заменой. Несколько уведомлений объединяются до ближайшей точки выполнения handlers. После `meta: flush_handlers` новый вызов возможен, если последующая задача снова уведомит handler.

![Открытые переменные ссылаются на переменные зашифрованного Vault](./assets/visual-guide/ans-vars-vault.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-vars-vault.png)

В `vars.yml` остаются несекретные параметры и ссылки, а реальные значения хранятся в зашифрованном `vault.yml`. На схеме условный пример идентификатора чата и фрагмент формата Vault, не готовые учётные данные. Vault защищает данные в состоянии хранения: в задачах, которые их используют, дополнительно нужны `no_log: true` и осторожность с diff.

## 6. Проверки перед выкладкой

![Check mode прогнозирует изменения, diff показывает разницу файлов на выбранной группе](./assets/visual-guide/ans-check-diff.png)

[Открыть схему в исходном размере](./assets/visual-guide/ans-check-diff.png)

`--check` симулирует только поддерживаемые модулями изменения. `command` и `shell` без `creates` или `removes` в check mode обычно пропускаются; зарегистрированная переменная может содержать результат с признаком `skipped`, а не ожидаемый stdout. `check_mode: false` позволяет задаче реально выполняться даже в пробном режиме. Не показывайте diff секретных файлов.

## 7. Практика: bootstrap и быстрая выкладка из CI

Первичная подготовка нового хоста требует ролей common, затем nginx: создать пользователя, каталоги, установить пакеты и разместить файлы. На уже подготовленном хосте CI может обновить только конфигурацию и витрину.

```yaml
- name: Разместить конфигурацию
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload nginx
  tags: [config]
```

Помечайте тегом config только нужные задачи template/copy, а не роль целиком: иначе тег унаследуют и задачи установки пакетов. Перед запуском:

```bash
ansible-playbook web.yml --syntax-check
ansible-playbook web.yml --tags config --list-tasks
ansible-playbook web.yml --tags config --check --diff
ansible-playbook web.yml --tags config
```

После выкладки проверьте /health, содержимое витрины и повторный запуск. Если акция должна выключаться, одного условия на copy недостаточно: при выключении необходимо отдельно обеспечить удаление ранее размещённой страницы (например, задачей file со state: absent на подходящем стенде). Не забывайте тег config и на этой задаче.

**Короткий ответ для собеседования:** Ansible описывает целевое состояние и приводит к нему хосты. Идемпотентность зависит от модуля и логики задачи. Произвольные скрипты требуют проверки состояния и корректного changed_when; handlers должны реагировать на настоящие изменения.

Документация: [Ansible playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/), [теги](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_tags.html), [check и diff](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html).

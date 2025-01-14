DD, [27.08.2024 19:41]
Описание файлов в проекте

1. .gitlab-ci.yml
Назначение - Конфигурация конвейера CI/CD для автоматизации сборки и развертывания инфраструктуры.
Основные задачи:
build_ansible - Создание Docker-образа с Ansible.
add_user - Добавление пользователя на сервер и настройка SSH-доступа.
general_deploy_job - Развертывание инфраструктуры на основе playbook master.yml.

2. hosts
Назначение - Инвентарь Ansible, содержащий список серверов и их параметры.
В прикрепленном примере написан в формате INI
Группы:
[allservers]: Все сервера, включая test1 и stats.
[cloud_client]: Группа, содержащая test1.

3. initial_user.yml
Назначение - Ansible playbook для создания пользователя и настройки его прав.
Основные задачи:
Обновление apt-кэша.
Создание пользователя superuser.
Настройка прав sudo для пользователя superuser.
Настройка SSH-ключей для пользователя superuser.

#Замечания и рекомендации
Можно добавить обработку ошибок в playbook initial_user.yml для повышения надежности, использовав ignore_errors
Задача может завершиться ошибкой, но это не должно прервать выполнение других задач.
- name: create the 'superuser' user
  user:
    name: superuser
    state: present
    createhome: yes
    shell: /bin/bash
  ignore_errors: yes

- В файле hosts можно использовать параметры группирования для улучшения структуры инвентаря.
Например:
[webservers]
web1 ansible_host=192.168.1.1
web2 ansible_host=192.168.1.11

[dbservers]
db1 ansible_host=192.168.1.2
db2 ansible_host=192.168.1.22

4. В результате выполнения задачи general_deploy_job будет развернута инфраструктура, описанная в master.yml, на серверах, указанных в файле hosts.


5. В файле requirements.yml находится конфигурации для Ansible коллекций и ролей.
Две коллекции:
community.zabbix версии 1.5.1: ресурсы для работы с Zabbix, системой мониторинга
ansible.posix версии 1.3.0: ресурсы для управления unix систем
cloudalchemy.node_exporter:  для сбора метрик в Prometheus

6. Файл main.yml задание_№1_DevOps\roles\moscow_region\tasks устанавливает таймзон на МСК

7. Файл main.yml задание_№1_DevOps\roles\cron_copy_files\tasks Crontab планировщик, будет в 4:35 утра ежедневно делать бекапы.

8. Файл main.yml задание_№1_DevOps\roles\cron_copy_files\defaults Это часть настроек бекапа, будет искать файлы резервных копий, извлекать из них даты и перемещать или обрабатывает их в соответствии с заданными параметрами. sed_regex: 's/.*_\([^-][^-]*\)-\([^-][^-]*\)-\([^_][^_]*\)_\([^-][^-]*\)-\([^-][^-]*\)-\([^.][^.]*\).*/\1-\2-\3 \4:\5:\6/'
date_shift: "-5 days"





## Для более подробной проверке на домашнем сервере под управлением ProxMox запустил 2 виртуалки.
На 1й развернул Ansible sudo apt install ansible и создал ssh ключи sudo ssh-copy-id dimon1@192.168.0.116, на 2й закинул ключи ssh - sudo ssh-copy-id dimon1@192.168.0.116

Для проверки работоспособности ключей вошел на сервер ssh dimon1@192.168.0.116 (вход успешный)

В файле hosts прописал свои параметры

~~~
  GNU nano 6.2                                                                       /etc/ansible/hosts
[my_group]
192.168.0.116 ansible_ssh_user=dimon1
~~~

В файле initial_user.yaml скорректировал путь до ключей и описал hosts my group

~~~ 
GNU nano 6.2                                                                 /etc/ansible/initial_user.yaml
- hosts: my_group
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Create the 'superuser' user
      user:
        name: superuser
        append: yes
        state: present
        createhome: yes
        shell: /bin/bash

    - name: Allow 'superuser' to have passwordless sudo
      lineinfile:
        dest: /etc/sudoers
        line: 'superuser ALL=(ALL) NOPASSWD: ALL'
        validate: 'visudo -cf %s'

    - name: Set up authorized keys for the superuser user
      authorized_key:
        user: superuser
        state: present
        key: "{{ lookup('file', '/home/dimon/.ssh/id_ed25519.pub') }}"
~~~

DD, [27.08.2024 19:41]
Далее командой запустил плейбук ansible-playbook -i /etc/ansible/hosts /etc/ansible/initial_user.yaml -K -vvvv (-К пароль, -vvv подробный режим отладки) 

Результат:

~~~
ok: [192.168.0.116] - мой Ip 2й виртуалки

TASK [Update apt cache] ***************

TASK [Create the 'superuser' user] ****************

TASK [Allow 'superuser' to have passwordless sudo] **********

TASK [Set up authorized keys for the superuser user] **************

PLAY RECAP ****************************************************************************************************************************************************************************
192.168.0.116              : ok=5    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
~~~
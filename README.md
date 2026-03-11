# Домашнее задание к занятию 3 "`Использование Ansible`" - `Белов Михаил`

## Подготовка к выполнению

1. Подготовьте в Yandex Cloud три хоста: для `clickhouse`, для `vector` и для `lighthouse`.
![VM's in YC](/img/vms_in_yc.png)
2. Репозиторий LightHouse находится [по ссылке](https://github.com/VKCOM/lighthouse).


## Основная часть
0. Создание play для Clickhouse и Vector (Д/з к Занятию 2)

`Создание play  для Clickhouse:`
```
# Наименование Play и указание хоста для развертывания:

- name: Install Clickhouse
  hosts: clickhouse-vm

  # Создание handler, отвечающего за перезапуск службы clickhouse:

  handlers:
    - name: Start clickhouse service
      become: true
      ansible.builtin.service:
        name: clickhouse-server
        state: restarted

  tasks:

    # Tasks по загрузке дистрибутивов Clickhouse (server, client, common-static):

    - block:
        - name: Get clickhouse client and server distrib
          ansible.builtin.get_url:
            url: "https://packages.clickhouse.com/rpm/stable/{{ item }}-{{ clickhouse_version }}.noarch.rpm"
            dest: "./{{ item }}-{{ clickhouse_version }}.rpm"
          with_items: "{{ clickhouse_packages[1:] }}"  # Пропускаем common-static, так как он другой архитектуры
        
        - name: Get clickhouse common static distrib
          ansible.builtin.get_url:
            url: "https://packages.clickhouse.com/rpm/stable/clickhouse-common-static-{{ clickhouse_version }}.x86_64.rpm"
            dest: "./clickhouse-common-static-{{ clickhouse_version }}.rpm"
      
      # При возникновении ошибки загрузки clickhouse-common-static будет отработан блок rescue:

      rescue:
        - name: Get clickhouse distrib fallback
          ansible.builtin.get_url:
            url: "https://packages.clickhouse.com/rpm/stable/clickhouse-common-static-{{ clickhouse_version }}.x86_64.rpm"
            dest: "./clickhouse-common-static-{{ clickhouse_version }}.rpm"
            
    # Task по установке загруженных пакетов Clickhouse:

    - name: Install clickhouse packages
      become: true
      ansible.builtin.yum:
        name:
          - clickhouse-common-static-{{ clickhouse_version }}.rpm
          - clickhouse-client-{{ clickhouse_version }}.rpm
          - clickhouse-server-{{ clickhouse_version }}.rpm

      # Вызов handler по перезапуску сервиса:

      notify: Start clickhouse service
    
    # Ожидание запуска службы:

    - name: Wait for clickhouse-server to start
      become: true
      ansible.builtin.wait_for:
        port: 9000
        host: 127.0.0.1
        delay: 5
        timeout: 30
      register: ch_started
      retries: 5
      until: ch_started is success

     # Task по принудительному запуску всех запрошенных handlers:
      
    - name: Flush handlers
      meta: flush_handlers
    
    # Task по созданию DB logs:

    - name: Create database
      ansible.builtin.command: "clickhouse-client -q 'create database logs;'"
      register: create_db
      failed_when: create_db.rc != 0 and create_db.rc !=82
      changed_when: create_db.rc == 0
    
    # Task по созданию таблицы some_logs с использованием 
  clickhouse-client:

    - name: Create table using clickhouse-client
      ansible.builtin.shell: |
        clickhouse-client \
          --user default \
          --password '' \
          --query "
            CREATE TABLE IF NOT EXISTS logs.some_logs (
                message String,
                timestamp DateTime DEFAULT now()
            ) ENGINE = MergeTree()
            ORDER BY timestamp;
          "
      become: false
      register: result
      changed_when: result.rc == 0
```

`Из-за проблем с зависимостями Vector с CentOS7 в качестве хостовой ОС была выбрана ОС Debian`

`Создание Play для Vector:`
```
# Наименование Play и указание хоста для его разверывания:

- name: Install Vector
  hosts: vector-vm

  # Handler для березапуска службы vector:

  handlers:
    - name: restart vector service
      become: true
      ansible.builtin.service:
        name: vector
        state: restarted
        daemon_reload: true

    # Task по копированию deb-пакета с локального компьютера на хост в облаке:

    - name: Vector | Install deb
      become: true
      ansible.builtin.copy:
        src: ./files/vector_0.53.0-1_amd64.deb
        dest: /tmp/vector_0.53.0-1_amd64.deb
        mode: '0644'
        
    # Установка Vector из пакета:

    - name: Install vector package
      become: true
      ansible.builtin.apt:
        deb: /tmp/vector_0.53.0-1_amd64.deb
        
    # Создание конфигурационного файла vector на основе шаблона:

    - name: Vector | Template config
      ansible.builtin.template:
        src: vector.yml.j2
        dest: vector.yml
        mode: "0644"
        owner: "{{ ansible_user_id }}"
        group: "{{ ansible_user_gid }}"
        validate: vector validate --no-environment --config-yaml %s
        

    # Создание сервиса systemd на основе шаблона для запуска службы vector;

    - name: Vector | create systemd unit
      become: true
      ansible.builtin.template:
        src: vector.service.j2
        dest: /etc/systemd/system/vector.service
        mode: "0644"
        # owner: "{{ ansible_user_id }}"
        # group: "{{ ansible_user_gid }}"
        owner: root
        group: root
        

    # Запуск Vector:

    - name: Vector | Start service
      become: true
      ansible.builtin.systemd:
        name: vector
        state: started
        daemon_reload: true
```
1. Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает LightHouse.
2. При создании tasks рекомендую использовать модули: `get_url`, `template`, `yum`, `apt`.
3. Tasks должны: скачать статику LightHouse, установить Nginx или любой другой веб-сервер, настроить его конфиг для открытия LightHouse, запустить веб-сервер.

`Play для установки и настройки Nginx:`
```
# Наименование Play и указание хоста для запуска Nginx:

- name: Install Nginx
  hosts: lighthouse-vm

 # Handler для перезапуска nginx:

  handlers:
    - name: start-nginx
      become: true
      command: nginx
    - name: reload-nginx
      become: true
      command: nginx -s reload
      
  # Установка пакета конфигурации репозитория epel-release (для возможности установить Nginx):

  tasks:
    - name: NGINX | Install epel-release
      become: true
      ansible.builtin.yum:
        name: epel-release
        state: present
    
    # Установка Nginx:

    - name: NGINX | Install NGINX
      become: true
      ansible.builtin.yum:
        name: nginx
        state: present
      notify: start-nginx
      
    # Создание конфигурации Nginx на основе шаблона:

    - name: NGINX | Create general config
      become: true
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: 0644
      notify: reload-nginx
```
`Play для установки Lighthouse аналогичен предыдущим play. Используется модуль git для загрузки репозитория:`
```
- name: Install Lighthouse
  hosts: lighthouse-vm
  handlers:
    - name: reload-nginx
      become: true
      command: nginx -s reload
      
  pre_tasks:
    - name: Lighthouse | Install dependencies
      become: true
      ansible.builtin.yum:
        name: git
        state: present
        
  tasks:
    - name: Lighthouse | Сopy from git
      git:
        repo: "{{ lighthouse_vcs }}"
        version: master
        dest: "{{ lighthouse_location_dir }}"
        
    - name: Lighthouse | Сreate lighthouse config
      become: true
      template:
        src: ./templates/lighthouse.conf.j2
        dest: /etc/nginx/conf.d/default.conf
        mode: 0644
      notify: reload-nginx
```
4. Подготовьте свой [inventory-файл prod.yml](/playbook/inventory/prod.yml).
5. Запустите ansible-lint site.yml и исправьте ошибки, если они есть.

![Start Playbook](/img/playbook_result.png)

6. Попробуйте запустить playbook на этом окружении с флагом `--check`.
```
ansible-playbook -i inventory/prod.yml site.yml --check
```

`Без изменений`

7. Запустите playbook на prod.yml окружении с флагом --diff. Убедитесь, что изменения на системе произведены.
```
ansible-playbook -i inventory/prod.yml site.yml --diff
```

`Без изменений`

8. Повторно запустите playbook с флагом --diff и убедитесь, что playbook идемпотентен.
```
ansible-playbook -i inventory/prod.yml site.yml --diff
```
`Без изменений`

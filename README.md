# Развертывание кластера Kubernetes (Ansible / Kubespray)

> **Главный репозиторий дипломного проекта:** [ShishelM/devops-diplom](https://github.com/ShishelM/devops-diplom)

Репозиторий содержит конфигурацию **Kubespray (`v2.26.0`)** для автоматического развертывания кластера **Kubernetes (`v1.30.4`)** в изолированной приватной сети Yandex Cloud с доступом через **Bastion-хост**.

---

## 1. Параметры и топология кластера

* **Версия Kubernetes:** `v1.30.4`
* **Сетевой плагин (CNI):** `Calico`
* **Контейнерный рантайм:** `containerd`
* **Состав узлов (приватный контур без публичных IP):**
  * `master-1` (`kube_control_plane`, `etcd`) — зона `ru-central1-a`
  * `worker-1` (`kube_node`) — зона `ru-central1-e`
  * `worker-2` (`kube_node`) — зона `ru-central1-d`
* **Сетевой доступ:** подключение Ansible ко всем приватным узлам выполняется через **Bastion-хост** с использованием `ProxyJump` (`ansible_ssh_common_args`).

---

## 2. Ключевые файлы конфигурации

* `inventory/mycluster/hosts.yaml` — инвентарь кластера с внутренними IP-адресами узлов и параметрами `ProxyJump` через Bastion-хост (автоматически генерируется Terraform).
* `inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml` — конфигурация параметров кластера:
  * `kube_version: v1.30.4`
  * `kube_network_plugin: calico`
  * `supplementary_addresses_in_ssl_keys:` — включение `127.0.0.1` в SAN TLS-сертификата API-сервера для работы `kubectl` через SSH-туннель.
  * `kubeconfig_localhost: true` — автоматическое сохранение `admin.conf` на управляющую машину после установки.
* `cluster.yml` — основной плейбук Kubespray для развертывания кластера.

---

## 3. Предварительные требования

* Python `3.10+` и виртуальное окружение (`venv`)
* Зависимости из файла `requirements.txt` (Ansible и сопутствующие библиотеки)
* Развёрнутая инфраструктура из репозитория [ShishelM/devops-diplom-terraform](https://github.com/ShishelM/devops-diplom-terraform) и настроенный SSH-ключ (`~/.ssh/id_ed25519`) для доступа к Bastion-хосту

---

## 4. Пошаговая инструкция по развертыванию

### Шаг 1. Подготовка окружения и установка зависимостей
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Шаг 2. Проверка доступности узлов через Bastion-хост
Проверить, что в `inventory/mycluster/hosts.yaml` указан актуальный внешний IP-адрес Bastion-хоста, и есть связность со всеми приватными нодами:
```bash
ansible -i inventory/mycluster/hosts.yaml all -m ping
```

### Шаг 3. Запуск развертывания кластера
```bash
ansible-playbook -i inventory/mycluster/hosts.yaml --become --become-user=root cluster.yml
```

### Шаг 4. Настройка локального доступа (`kubectl`) через SSH-туннель
1. Копирование конфига кластера и перенаправление API-сервера на локальный порт `6443`:
   ```bash
   mkdir -p ~/.kube
   cp inventory/mycluster/artifacts/admin.conf ~/.kube/config
   sed -i 's/10\.10\.1\.[0-9]\+:6443/127.0.0.1:6443/g' ~/.kube/config
   chmod 600 ~/.kube/config
   ```
2. Открытие фонового SSH-туннеля до `master-1` через Bastion-хост:
   ```bash
   ssh -fN -L 6443:<MASTER_INTERNAL_IP>:6443 ubuntu@<BASTION_EXTERNAL_IP>
   ```
3. Состояние узлов кластера (для контроля):
   ```bash
   kubectl get nodes -o wide
   ```

# Развертывание кластера Kubernetes (Ansible / Kubespray)

Репозиторий содержит конфигурацию Kubespray для развертывания кластера Kubernetes `v1.30.4` (1 control-plane + 2 worker-ноды, CNI Calico) на виртуальных машинах в Yandex Cloud.

## Структура
* `inventory/mycluster/hosts.yaml` — инвентарь кластера (автоматически генерируется Terraform).
* `inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml` — параметры кластера и внешний IP мастера в TLS-сертификатах API.

## Запуск
```bash
pip install -r requirements.txt
ansible-playbook -i inventory/mycluster/hosts.yaml --become --become-user=root cluster.yml
```

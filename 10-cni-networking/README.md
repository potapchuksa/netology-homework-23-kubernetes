# Домашнее задание к занятию «Как работает сеть в K8s». Потапчук Сергей.

### Цель задания

Настроить сетевую политику доступа к подам.

### Чеклист готовности к домашнему заданию

1. Кластер K8s с установленным сетевым плагином Calico.

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Документация Calico](https://www.tigera.io/project-calico/).
2. [Network Policy](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
3. [About Network Policy](https://docs.projectcalico.org/about/about-network-policy).

-----

### Задание 1. Создать сетевую политику или несколько политик для обеспечения доступа

1. Создать deployment'ы приложений frontend, backend и cache и соответсвующие сервисы.
2. В качестве образа использовать network-multitool.
3. Разместить поды в namespace App.
4. Создать политики, чтобы обеспечить доступ frontend -> backend -> cache. Другие виды подключений должны быть запрещены.
5. Продемонстрировать, что трафик разрешён и запрещён.

### Решение

В девятой домашке сеть поднимал Flannel. Он выдаёт подам адреса, но правила NetworkPolicy не применяет, а в чеклисте этого задания нужен Calico. Ставить Calico поверх уже работающего Flannel я не стал: с версии 3.26 так ломается сеть подов. Сначала снимаю Flannel, потом поставлю Calico на ту же сеть подов `10.244.0.0/16`.

Удаляю DaemonSet, namespace и права Flannel:

```bash
kubectl delete daemonset -n kube-flannel kube-flannel-ds --ignore-not-found
kubectl delete ns kube-flannel --ignore-not-found
kubectl delete clusterrole flannel --ignore-not-found
kubectl delete clusterrolebinding flannel --ignore-not-found
```

![](img/img-01-01.png)

DaemonSet, namespace, ClusterRole и ClusterRoleBinding Flannel удалены.

На каждой ноде убираю конфиг CNI и интерфейсы `cni0` и `flannel.1`. Если их оставить, маршруты старой сети `10.244.0.0/16` перехватят трафик Calico.

```bash
for ip in 161 162 163 164 165 166 167; do
  echo "=== 192.168.100.$ip ==="
  ssh -o StrictHostKeyChecking=no sergey@192.168.100.$ip '
    sudo rm -f /etc/cni/net.d/10-flannel.conflist /etc/cni/net.d/10-flannel.conf
    sudo ip link delete cni0 2>/dev/null || true
    sudo ip link delete flannel.1 2>/dev/null || true
    echo "--- /etc/cni/net.d ---"
    sudo ls -A /etc/cni/net.d
    echo "--- links ---"
    ip -br link | grep -E "flannel|cni0|cali|tunl" || echo "old links gone"
  '
done
```

![](img/img-01-02.png)

В `/etc/cni/net.d` остался только служебный файл `.kubernetes-cni-keep`, интерфейсов Flannel нет.

Calico 3.33.1 на этих машинах не стартует. Процессор хоста — Xeon E5345, у него нет `sse4_2` и `popcnt`, а ВМ уже в режиме `host-passthrough`, так что гость видит тот же набор команд. С версии 3.31 образы Calico собраны под x86-64-v2 и на таком CPU сразу завершаются. Ставлю 3.30.7: это последний выпуск, который здесь запускается.

Скачиваю манифест для v3.30.7:

```bash
curl -fsSL -o /tmp/calico-3.30.yaml \
  https://raw.githubusercontent.com/projectcalico/calico/v3.30.7/manifests/calico.yaml
```

В DaemonSet `calico-node` раскомментирую пул подов и ставлю сеть кластера, ту же, что в `kubeadm init`. В файле переменная была закомментирована со значением `192.168.0.0/16`:

```yaml
- name: CALICO_IPV4POOL_CIDR
  value: "10.244.0.0/16"
```

Рядом с `IP=autodetect` добавляю выбор адреса по маршруту до шлюза `192.168.100.1`. На master-1 рядом с `192.168.100.161` висит VIP `192.168.100.160`, без этого Calico мог бы объявить нодой VIP:

```yaml
- name: IP
  value: "autodetect"
- name: IP_AUTODETECTION_METHOD
  value: "can-reach=192.168.100.1"
```

Применяю уже изменённый файл:

```bash
kubectl apply -f /tmp/calico-3.30.yaml
```

После установки `calico-node` на всех семи нодах `Running`, пул `default-ipv4-ippool` — `10.244.0.0/16` с IPIP. Старые поды CoreDNS остались с адресами Flannel и не проходили readiness, поэтому DNS не отвечал. Я их пересоздал, новые адреса уже из пула Calico: `10.244.220.194` и `10.244.86.130`. `nslookup kubernetes.default` из пода возвращает `10.96.0.1`.

Namespace в задании назван `App`. Kubernetes принимает имя namespace только строчными буквами, поэтому он называется `app`. Образ тот же, что в четвёртой домашке: `wbitt/network-multitool`, HTTP на порту 80.

Сначала закрываю в `app` весь вход и выход. Потом открываю только цепочку: frontend ходит на backend:80, backend ходит на cache:80. Вход на frontend не открываю, с cache на backend тоже. С каждого пода дополнительно выпускаю DNS к CoreDNS, иначе имя сервиса не резолвится и по ответу не отличить запрет политики от поломки DNS.

Манифесты: `00-namespace.yaml`, `01-frontend.yaml`, `02-backend.yaml`, `03-cache.yaml`, `04-network-policies.yaml`.

```bash
kubectl apply -f 00-namespace.yaml -f 01-frontend.yaml -f 02-backend.yaml -f 03-cache.yaml -f 04-network-policies.yaml
```

Сразу после применения политик разрешённые запросы тоже обрывались по таймауту. На backend SYN приходил не с адреса пода frontend, а с адреса `tunl0` той ноды, где frontend запущен. В `POSTROUTING` осталась цепочка `FLANNEL-POSTRTG` от удалённого Flannel. Исключение в ней было только для старой подсети ноды, а блоки Calico в неё не входят, поэтому трафик пода к поду попадал в `MASQUERADE`. Политика ищет под с меткой `app=frontend` и такой пакет отбрасывает. Без политик conntrack снимал подмену на обратном пути, поэтому проверка без правил проходила. Цепочку `FLANNEL-POSTRTG` снял на всех нодах.

После этого запрос с frontend на IP пода backend и с backend на IP пода cache возвращает 200. Прямой запрос с frontend на IP пода cache обрывается по таймауту.

Та же матрица по именам Service.

```bash
kubectl exec -n app deploy/frontend -- curl -m 5 -sS -o /dev/null -w "frontend -> backend: %{http_code}\n" http://backend || true
kubectl exec -n app deploy/backend -- curl -m 5 -sS -o /dev/null -w "backend -> cache: %{http_code}\n" http://cache || true
kubectl exec -n app deploy/frontend -- curl -m 5 -sS -o /dev/null -w "frontend -> cache: %{http_code}\n" http://cache || true
kubectl exec -n app deploy/backend -- curl -m 5 -sS -o /dev/null -w "backend -> frontend: %{http_code}\n" http://frontend || true
kubectl exec -n app deploy/cache -- curl -m 5 -sS -o /dev/null -w "cache -> backend: %{http_code}\n" http://backend || true
kubectl exec -n app deploy/cache -- curl -m 5 -sS -o /dev/null -w "cache -> frontend: %{http_code}\n" http://frontend || true
```

![](img/img-01-03.png)

![](img/img-01-04.png)

`frontend -> backend` и `backend -> cache` отвечают `200`. Остальные четыре запроса обрываются по таймауту, код `000`. Открыта только цепочка frontend → backend → cache.

### Правила приёма работы

1. Домашняя работа оформляется в своём Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.

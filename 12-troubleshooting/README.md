# Домашнее задание к занятию Troubleshooting. Потапчук Сергей.

### Цель задания

Устранить неисправности при деплое приложения.

### Чеклист готовности к домашнему заданию

1. Кластер K8s.

-----

### Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:

```shell
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```

2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
4. Продемонстрировать, что проблема решена.

### Решение

Ставлю файл как в задании.

```bash
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```

![](img/img-01-01.png)

Команда не создаёт объекты и пишет, что namespace `web` и `data` не найдены. Проверяю, есть ли такие имена.

```bash
kubectl get ns
```

![](img/img-01-02.png)

`web` и `data` в списке нет. Открываю файл, чтобы понять, откуда `apply` их взял. В нём три объекта: два Deployment и Service. У `web-consumer` в `metadata.namespace` стоит `web`, у `auth-db` стоит `data`. Объекта `kind: Namespace` среди них нет, поэтому кластеру некуда положить эти три объекта.

Создаю недостающие namespace и ставлю тот же файл снова. Манифест: `00-namespaces.yaml`.

```bash
kubectl apply -f 00-namespaces.yaml
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
kubectl get pods -n web
kubectl get pods -n data
```

![](img/img-01-03.png)

Поды доходят до `Running`, падения нет. Единственный процесс в `web-consumer` крутит `curl` в цикле и пишет результат в свой вывод. Ошибка подключения будет в логе, не в колонке `STATUS`.

```bash
kubectl logs -n web deploy/web-consumer --tail=15
kubectl get svc -n web
kubectl get svc -n data
```

![](img/img-01-04.png)

В логе `curl: (6) Couldn't resolve host 'auth-db'`. В namespace `web` Service нет. `auth-db` есть в `data`, ClusterIP `10.106.107.175`, порт 80. Короткое имя из пода достраивается суффиксом своего namespace, то есть до `auth-db.web.svc.cluster.local`. До Service в `data` это имя не приводит.

В команде контейнера меняю адрес на `auth-db.data`: поиск даёт `auth-db.data.svc.cluster.local`. Заодно печатаю только код ответа, без страницы nginx каждые пять секунд. Исправленный файл: `01-task-fixed.yaml`. `kubectl apply` обновляет шаблон пода у уже существующего Deployment `web-consumer`. Шаблон изменился, поэтому старые поды заменяются новыми. `auth-db` в файле тот же, его шаблон не меняется.

```bash
kubectl apply -f 01-task-fixed.yaml
kubectl get pods -n web
kubectl rollout status deploy/web-consumer -n web
kubectl logs -n web deploy/web-consumer --tail=10
```

![](img/img-01-05.png)

![](img/img-01-06.png)

`apply` пишет `web-consumer configured`, Deployment и Service `auth-db` остаются `unchanged`. Поды нового шаблона `75d7f96966` поднимаются, старые `d74574bc` уходят в `Terminating`. `rollout status` дожидается конца замены. В логе нового пода строки `200`: `web-consumer` доходит до `auth-db`.

### Правила приёма работы

1. Домашняя работа оформляется в своём Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.

# Домашнее задание к занятию «Сетевое взаимодействие в Kubernetes - Викторов Михаил»

## **Задание 1: Настройка Service (ClusterIP и NodePort)**
### **Задача**
Развернуть приложение из двух контейнеров (`nginx` и `multitool`) и обеспечить доступ к ним:
- Внутри кластера через **ClusterIP**.
- Снаружи через **NodePort**.

### **Шаги выполнения**
1. **Создать Deployment** с двумя контейнерами:
   - `nginx` (порт `80`).
   - `multitool` (порт `8080`).
   - Количество реплик: `3`.
2. **Создать Service типа ClusterIP**, который:
   - Открывает `nginx` на порту `9001`.
   - Открывает `multitool` на порту `9002`.
3. **Проверить доступность** изнутри кластера:
```bash
 kubectl run test-pod --image=wbitt/network-multitool --rm -it -- sh
 curl <service-name>:9001 # Проверить nginx
 curl <service-name>:9002 # Проверить multitool
```
4. **Создать Service типа NodePort** для доступа к `nginx` снаружи.
5. **Проверить доступ** с локального компьютера:
```bash
 curl <node-ip>:<node-port>
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-multi-container.yaml`
  - `service-clusterip.yaml`
  - `service-nodeport.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

---
## **Задание 2: Настройка Ingress**
### **Задача**
Развернуть два приложения (`frontend` и `backend`) и обеспечить доступ к ним через **Ingress** по разным путям.

### **Шаги выполнения**
1. **Развернуть два Deployment**:
   - `frontend` (образ `nginx`).
   - `backend` (образ `wbitt/network-multitool`).
2. **Создать Service** для каждого приложения.
3. **Включить Ingress-контроллер**:
```bash
 microk8s enable ingress
   ```
4. **Создать Ingress**, который:
   - Открывает `frontend` по пути `/`.
   - Открывает `backend` по пути `/api`.
5. **Проверить доступность**:
```bash
 curl <host>/
 curl <host>/api
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-frontend.yaml`
  - `deployment-backend.yaml`
  - `service-frontend.yaml`
  - `service-backend.yaml`
  - `ingress.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

---
## Шаблоны манифестов с учебными комментариями
### **1. Deployment (nginx + multitool)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: # ПРИМЕР: "multi-container-app"
spec:
  replicas: # ЗАДАНИЕ: Укажите количество реплик
  selector:
    matchLabels:
      app: # ДОПОЛНИТЕ: Метка для селектора
  template:
    metadata:
      labels:
        app: # ПОВТОРИТЕ метку из selector.matchLabels
    spec:
      containers:
 - name: # ЗАДАНИЕ: Название первого контейнера
        image: nginx
        ports:
 - containerPort: 80
 - name: multitool
        image: wbitt/network-multitool
        ports:
 - containerPort: 8080
        env:
 - name: HTTP_PORT
          value: "8080" # КЛЮЧЕВОЙ МОМЕНТ: Порт должен совпадать с containerPort
```
### **2. Ingress (для frontend и backend)**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: # ЗАДАНИЕ: Придумайте имя, допустим example-ingress
  annotations:  # ВАЖНО: Эта аннотация нужна для rewrite правил
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
 - http:
      paths:
 - path: /
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя frontend Service
            port:
              number: 80
 - path: /api # КЛЮЧЕВОЙ ПУТЬ: API endpoint
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя backend Service
            port:
              number: 80
```
---

## Решение

## Задание 1: Настройка Service (ClusterIP и NodePort)

- [deployment-multi-container.yaml](manifests/deployment-multi-container.yaml)
- [service-clusterip.yaml](manifests/service-clusterip.yaml)
- [service-nodeport.yaml](manifests/service-nodeport.yaml)

Deployment `multi-container-app` запустил три реплики. В каждом Поде nginx слушает порт `80`, а multitool - `8080`. У всех трёх Подов готовы оба контейнера.

Service `multi-container` типа `ClusterIP` направляет запросы с порта `9001` на nginx и с порта `9002` на multitool. EndpointSlice содержит IP всех трёх Подов. Из отдельного Пода `test-pod` оба запроса вернули HTTP `200` и страницы соответствующих приложений.

![Три Пода, три адреса в EndpointSlice и ответы ClusterIP на портах 9001 и 9002](shots/01-clusterip.png)

Service `nginx-nodeport` открывает nginx на порту узла `30080`. Запрос с локальной машины к `http://153.51.179.86:30080/` вернул HTTP `200` и страницу nginx.

![Ответ nginx через NodePort с локальной машины](shots/02-nodeport.png)

## Задание 2: Настройка Ingress

- [deployment-frontend.yaml](manifests/deployment-frontend.yaml)
- [deployment-backend.yaml](manifests/deployment-backend.yaml)
- [service-frontend.yaml](manifests/service-frontend.yaml)
- [service-backend.yaml](manifests/service-backend.yaml)
- [ingress.yaml](manifests/ingress.yaml)

В K3s уже работает Ingress-контроллер Traefik. Создал Deployment и Service для `frontend` с nginx и для `backend` с multitool. Ingress класса `traefik` обслуживает имя `netology.test`. Путь `/` ведёт к `frontend`, а `/api` - к `backend`. Правило `StripPrefix` убирает `/api` перед отправкой запроса к multitool, который отдаёт страницу по `/`.

Проверил оба маршрута с локальной машины через `curl --resolve`. Запрос к `/` вернул страницу nginx, а запрос к `/api` - страницу multitool с именем Пода `backend`. Оба запроса вернули HTTP `200`.

![Traefik, Ingress и ответы приложений по путям / и /api](shots/03-ingress.png)

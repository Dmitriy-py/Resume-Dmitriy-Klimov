# РЕЗЮМЕ

# Дмитрий Климов — DevOps Engineer

# Дмитрий Климов — DevOps Engineer

**Тамбов, Россия** · Готов к удалённой работе, гибридному формату и релокации по договорённости  
**Email:** [dik.demon@mail.ru](mailto:dik.demon@mail.ru)  
**Telegram:** [@dmitriyklimo](https://t.me/dmitriyklimo)  
**GitHub:** [github.com/Dmitriy-py](https://github.com/Dmitriy-py)

---

## Профессиональный профиль

DevOps-инженер с практическим опытом оптимизации инфраструктуры, построения внутренних платформ для разработки и вычислений, автоматизации CI/CD, контейнеризации и работы с Kubernetes.

На текущем месте работы консолидировал парк из более чем 10 мини-серверов в 1–3 производительных узла, организовал rootless-изоляцию сервисов и защищённый доступ через WireGuard. Спроектировал и внедрил платформу для команды ML-разработчиков на базе JupyterHub и Dask с использованием общих GPU-ресурсов.

Работаю с Linux, GitLab CI/CD, GitHub Actions, Podman, Docker, Docker Compose, Kubernetes, K3s, Terraform, Ansible, Argo CD, Helm, Prometheus и Grafana. Имею инженерный бэкграунд в КИПиА, системно подхожу к диагностике инцидентов, поиску первопричин проблем и документированию решений.

---

## Опыт работы

### DevOps Engineer / Infrastructure Engineer

**Akatosphera** · 09.2026 — настоящее время

#### Оптимизация инфраструктуры и вычислительных ресурсов

- Консолидировал парк из более чем 10 разрозненных мини-серверов в 1–3 производительных узла.
- Снизил сложность сопровождения инфраструктуры и высвободил вычислительные ресурсы.
- Организовал запуск сервисов в rootless-режиме с изоляцией Docker/Docker Compose-окружений по системным пользователям.
- Настроил защищённый доступ к внутренним сервисам через WireGuard VPN.
- Работал с Linux-серверами, сетевой связностью, доступом к сервисам и контейнерной инфраструктурой.

#### Платформа для ML-разработки и распределённых вычислений

- Спроектировал и внедрил внутреннюю платформу для команды из 8–10 ML-разработчиков.
- Развернул JupyterHub и JupyterLab для работы разработчиков через веб-интерфейс.
- Настроил Dask Scheduler для распределения вычислительных задач.
- Организовал использование общих GPU-ресурсов: 2–3 видеокарты.
- Снизил простои оборудования и конфликты при совместном использовании GPU.
- Автоматизировал настройку и сопровождение инфраструктуры.

#### Автоматизация и доставка приложений

- Использовал Terraform для описания инфраструктуры.
- Использовал Ansible для настройки серверов и сервисов.
- Разворачивал приложения в Kubernetes/K3s.
- Применял Argo CD и GitOps-подход для доставки приложений.
- Упаковывал приложения в Helm charts.
- Использовал GitHub Actions для интеграции и сборки.
- Работал с Python, Bash, Nginx и сервисами Yandex Cloud.

---

## Технические навыки

### Git и CI/CD

- Git: ветвление, merge, rebase, cherry-pick, разрешение конфликтов.
- GitLab Self-Managed, GitLab CI/CD, GitHub, GitHub Actions.
- Построение CI/CD-пайплайнов: `cleanup` → `build` → `push to registry` → `deploy`.
- GitLab Runner с Shell Executor.
- GitFlow и Trunk-Based Development.
- Semantic Versioning.

### Контейнеризация и Registry

- Podman, Docker, Docker Compose.
- Rootless-контейнеры и изоляция сервисов по системным пользователям.
- Dockerfile и Containerfile.
- Multi-stage builds.
- OCI/Docker Registry.
- Сборка, тегирование и публикация контейнерных образов.
- Локальный insecure OCI Registry.
- Настройка доступа Kubernetes/K3s к локальному Registry.
- Диагностика и очистка Podman build-кэша.

### Kubernetes, Helm и GitOps

- Kubernetes, K3s.
- Deployment, Pod, Service, Namespace, NodePort.
- PersistentVolumeClaim, StorageClass, ConfigMap, Secret.
- Resource Requests и Limits.
- Диагностика состояний `Pending`, `CrashLoopBackOff`, Kubernetes Events и логов Pod.
- Kubernetes API и Python Kubernetes Client.
- Helm charts: установка, настройка и развёртывание приложений.
- Argo CD и GitOps-подход.
- Nginx Ingress Controller.

### IaC и автоматизация

- Terraform: создание инфраструктуры в Yandex Cloud.
- Ansible: inventory, playbooks, roles.
- Kubespray: развёртывание Kubernetes-кластера.
- Bash-скрипты для автоматизации задач.
- Python для автоматизации и интеграции с API.
- YAML-манифесты Kubernetes и GitLab CI/CD.

### Мониторинг и логирование

- Prometheus и Grafana.
- cAdvisor.
- Kubernetes Metrics API (`metrics.k8s.io`).
- Сбор и визуализация CPU/RAM-метрик Kubernetes Pods.
- Loki и Promtail.
- Анализ логов контейнеров и Kubernetes Events.

### Linux, сети и базы данных

- Linux: Debian, Ubuntu Server, AlmaLinux, CentOS.
- TCP/IP, DNS, HTTP/HTTPS.
- Nginx, reverse proxy.
- WireGuard VPN.
- PostgreSQL, MySQL, Redis.
- JupyterHub, JupyterLab, Dask Scheduler.
- Базовое знакомство с RabbitMQ и ClickHouse.

---

## Проекты

## DevFlow Control Plane

Веб-приложение для мониторинга Kubernetes/K3s-кластера и запуска типовых сервисов через интерфейс.

Проект развернут в собственной DevOps-лаборатории. Frontend и backend работают в отдельных rootless Podman-окружениях, а шаблонные приложения разворачиваются в K3s-кластере через Kubernetes API.

### Реализовано

- Backend на FastAPI.
- Frontend на React и TypeScript.
- Авторизация пользователей.
- Хранение подключений к Kubernetes-кластерам.
- Подключение к Kubernetes API через kubeconfig.
- Просмотр Pods, Namespaces и Services.
- Просмотр логов Pod и Kubernetes Events.
- Отображение Node, Pod IP, статуса и количества рестартов контейнеров.
- Отображение CPU/RAM-метрик через Kubernetes Metrics API.
- Графики потребления CPU и памяти.
- Управление количеством реплик Deployment.
- Удаление Deployment и Service через интерфейс.
- Создание Namespace через веб-интерфейс.
- Quick Templates для Nginx, Redis, PostgreSQL, MongoDB и Python.
- Создание Kubernetes Deployment, Service и PersistentVolumeClaim.
- Добавление Resource Requests/Limits для запускаемых контейнеров.
- Доступ к развернутым сервисам через NodePort.
- Проверен полный цикл развёртывания Nginx в K3s: Deployment, Service, NodePort, запуск Pod на worker-ноде и открытие сервиса в браузере.

### CI/CD и доставка

- GitLab CI/CD pipeline.
- GitLab Runner с Shell Executor и Podman.
- Сборка backend и frontend OCI-образов.
- Публикация образов в локальный OCI Registry.
- Автоматический деплой backend и frontend после успешной сборки.
- Backend и frontend запускаются от отдельных системных пользователей.
- При деплое используется `--pull=always`.
- Реализована отдельная CI-стадия очистки неиспользуемого Podman build-кэша для контроля места на GitLab Runner.

### Стек

`Python` · `FastAPI` · `React` · `TypeScript` · `PostgreSQL` · `Kubernetes` · `K3s` · `Podman` · `GitLab CI/CD` · `OCI Registry` · `Prometheus Metrics API`

---

## Домашняя DevOps-лаборатория

Лабораторная инфраструктура для практики CI/CD, контейнеризации, Kubernetes, GitOps и мониторинга.

### Реализованная инфраструктура

- Сервер виртуализации Proxmox.
- Виртуальные машины и контейнеры для сервисов лаборатории.
- K3s-кластер из master- и worker-ноды.
- GitLab Self-Managed.
- GitLab Runner с Shell Executor.
- Локальный OCI/Docker Registry.
- Rootless Podman-окружения.
- Изолированный запуск backend-сервисов от системных пользователей.
- Раздельный запуск frontend и backend DevFlow.
- Argo CD для GitOps-развёртываний.
- Настройка взаимодействия K3s с локальным Registry.
- Работа с StorageClass и PersistentVolumeClaim.
- Настройка NodePort-доступа к Kubernetes-сервисам.
- Мониторинг и диагностика Kubernetes Pods.
- Получение CPU/RAM-метрик через Metrics API.
- Контроль дискового пространства и Podman build-кэша.

### Стек

`Proxmox` · `AlmaLinux` · `Ubuntu Server` · `Kubernetes` · `K3s` · `GitLab` · `GitLab CI/CD` · `Podman` · `Argo CD` · `Nginx` · `Prometheus` · `Grafana`

---

## Дипломный проект: Infrastructure as Code, Kubernetes и Observability в Yandex Cloud

**Репозиторий:**  
[github.com/Dmitriy-py/Graduation-project](https://github.com/Dmitriy-py/Graduation-project)

Дипломный проект по развёртыванию Kubernetes-инфраструктуры в Yandex Cloud с использованием Infrastructure as Code, Configuration as Code, CI/CD и инструментов наблюдаемости.

### Реализовано

- Создание инфраструктуры в Yandex Cloud через Terraform:
  - VPC;
  - control-plane node;
  - worker-ноды Kubernetes.
- Развёртывание Kubernetes-кластера с помощью Kubespray и Ansible.
- Настройка containerd в качестве container runtime.
- Настройка Calico CNI для сетевого взаимодействия в Kubernetes-кластере.
- Развёртывание Nginx Ingress Controller.
- Настройка доступа к сервисам через Ingress и NodePort.
- Настройка CI/CD в GitHub Actions:
  - сборка контейнерного образа;
  - публикация в Yandex Container Registry;
  - автоматическое развёртывание Kubernetes Deployment, Service и Ingress.
- Развёртывание observability-стека:
  - Prometheus для сбора метрик;
  - Grafana для визуализации;
  - Loki и Promtail для централизованного сбора и анализа логов.
- Подготовка Kubernetes-манифестов и документации по развёртыванию инфраструктуры.

### Стек

`Yandex Cloud` · `Terraform` · `Ansible` · `Kubespray` · `Kubernetes` · `containerd` · `Calico` · `Nginx Ingress Controller` · `GitHub Actions` · `Yandex Container Registry` · `Prometheus` · `Grafana` · `Loki` · `Promtail`

---

## Образование

### Нетология — DevOps-инженер

**2026** · Диплом с отличием

Основные направления обучения:

- Linux и сетевые основы.
- Git и GitHub.
- Docker и Docker Compose.
- Kubernetes.
- Terraform.
- Ansible.
- CI/CD.
- Мониторинг и логирование.
- Yandex Cloud.

**Подтверждение обучения:**  
[netolo.gy/drFy](https://netolo.gy/drFy)

### Инженер КИПиА

Техническое образование в области автоматизации, контроля технологических процессов и диагностики инженерных систем.

---

## Дополнительная информация

- Системно подхожу к диагностике инцидентов.
- Ищу первопричины проблем, а не только устраняю симптомы.
- Документирую настройки и инфраструктурные решения.
- Имею практический опыт работы с Linux-консолью.
- Понимаю основы Agile-подходов и командной разработки.
- Русский язык — родной.
- Английский — чтение технической документации и базовое профессиональное общение.

---

## Интересующие позиции

- DevOps Engineer.
- Cloud / Infrastructure Engineer.
- Platform Engineer.
- Linux System Administrator с развитием в DevOps.
- Junior/Middle SRE.

---

## Контакты

- Telegram: [@dmitriyklimo](https://t.me/dmitriyklimo)
- Email: [dik.demon@mail.ru](mailto:dik.demon@mail.ru)
- GitHub: [github.com/Dmitriy-py](https://github.com/Dmitriy-py)
- Локация: Тамбов, Россия
- Формат работы: удалённо / гибрид / релокация по договорённости

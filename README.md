# РЕЗЮМЕ

# Дмитрий Климов — DevOps Engineer

**Тамбов, Россия** · Готов к удалённой работе, гибридному формату и релокации по договорённости  
**Email:** [dik.demon@mail.ru](mailto:dik.demon@mail.ru)  
**Telegram:** [@dmitriyklimo](https://t.me/dmitriyklimo)  
**GitHub:** [github.com/Dmitriy-py](https://github.com/Dmitriy-py)

---

## Профессиональный профиль

DevOps-инженер с практическим опытом построения лабораторной инфраструктуры, автоматизации CI/CD, контейнеризации приложений и работы с Kubernetes.

Работаю с Linux, GitLab CI/CD, GitHub Actions, Podman, Docker, Kubernetes, Terraform, Ansible, Argo CD, Prometheus и Grafana. Развиваю проекты полного цикла: от настройки серверов и виртуализации до сборки OCI-образов, публикации в Registry и автоматического развёртывания сервисов.

Технический бэкграунд в КИПиА помогает системно подходить к диагностике проблем, анализировать причины сбоев и документировать принятые решения.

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
- Сборка, тегирование и публикация OCI-образов.
- Локальный insecure Registry.
- Настройка доступа Kubernetes/K3s к локальному Registry.
- Диагностика и очистка Podman build-кэша.

### Kubernetes и GitOps

- Kubernetes, K3s.
- Deployment, Pod, Service, Namespace, NodePort.
- PersistentVolumeClaim, StorageClass, ConfigMap, Secret.
- Requests и Limits.
- Диагностика состояний `Pending`, `CrashLoopBackOff`, Kubernetes Events и логов Pod.
- Работа с Kubernetes API через Python Kubernetes Client.
- Helm: установка и настройка приложений.
- Argo CD и GitOps-подход к развёртыванию приложений.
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
- Сбор и отображение CPU/RAM-метрик Kubernetes Pods.
- Loki и Promtail.
- Анализ логов контейнеров и Kubernetes Events.

### Linux, сети и базы данных

- Linux: Debian, Ubuntu Server, AlmaLinux, CentOS.
- TCP/IP, DNS, HTTP/HTTPS.
- Nginx, reverse proxy.
- WireGuard VPN.
- PostgreSQL, MySQL, Redis.
- Базовое знакомство с RabbitMQ и ClickHouse.

---

## Проекты

## DevFlow Control Plane

Веб-приложение для мониторинга Kubernetes/K3s-кластера и запуска типовых сервисов через интерфейс.

Проект развёрнут в собственной лабораторной инфраструктуре. Frontend и backend приложения работают в отдельных rootless Podman-окружениях, а шаблонные приложения разворачиваются в K3s-кластере через Kubernetes API.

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
- Создание Kubernetes Deployment, Service, PersistentVolumeClaim.
- Добавление Resource Requests/Limits для разворачиваемых контейнеров.
- Доступ к сервисам через NodePort.
- Проверен полный цикл развёртывания Nginx в K3s: Deployment, Service, NodePort, запуск Pod на worker-ноде и открытие сервиса в браузере.

### CI/CD и доставка

- GitLab CI/CD pipeline.
- GitLab Runner с Shell Executor и Podman.
- Сборка backend и frontend OCI-образов.
- Публикация образов в локальный OCI Registry.
- Автоматический деплой backend и frontend после успешной сборки.
- Backend и frontend запускаются от отдельных системных пользователей.
- При деплое используется `--pull=always`.
- Добавлена CI-стадия очистки неиспользуемого Podman build-кэша для контроля места на GitLab Runner.

### Стек

`Python` · `FastAPI` · `React` · `TypeScript` · `PostgreSQL` · `Kubernetes` · `K3s` · `Podman` · `GitLab CI/CD` · `OCI Registry` · `Prometheus Metrics API`

Исходные проекты и другие практические работы:  
[GitHub профиль Дмитрия Климова](https://github.com/Dmitriy-py)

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
- Контроль использования дискового пространства и Podman build-кэша.

### Стек

`Proxmox` · `AlmaLinux` · `Ubuntu Server` · `Kubernetes` · `K3s` · `GitLab` · `GitLab CI/CD` · `Podman` · `Argo CD` · `Nginx` · `Prometheus` · `Grafana`

---

## Дипломный проект: Infrastructure as Code, Kubernetes и Observability в Yandex Cloud

**Репозиторий:**  
[github.com/Dmitriy-py/Graduation-project](https://github.com/Dmitriy-py/Graduation-project)

Дипломный практикум по развёртыванию Kubernetes-инфраструктуры в Yandex Cloud с использованием Infrastructure as Code, Configuration as Code, CI/CD и инструментов наблюдаемости.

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
  - публикация образа в Yandex Container Registry;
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

Профиль обучения:  
[netolo.gy/drFy](https://netolo.gy/drFy)

### Инженер КИПиА

Техническое образование в области автоматизации, контроля технологических процессов и диагностики инженерных систем.

---

## Дополнительная информация

- Умею работать с Linux-консолью и технической документацией.
- Системно подхожу к диагностике инцидентов.
- Ищу первопричины проблем, а не только устраняю симптомы.
- Документирую настройки и инфраструктурные решения.
- Понимаю основы Agile-подходов и командной разработки.
- Русский язык — родной.
- Английский — чтение технической документации и базовое профессиональное общение.

---

## Интересующие позиции

- Junior DevOps Engineer.
- DevOps Engineer.
- Cloud / Infrastructure Engineer.
- Linux System Administrator с развитием в DevOps.
- SRE Intern / Junior SRE.

Готов развиваться в production-инфраструктуре и работать с Linux, CI/CD, контейнеризацией, Kubernetes, IaC, мониторингом и облачной инфраструктурой.

---

## Контакты

- Telegram: [@dmitriyklimo](https://t.me/dmitriyklimo)
- Email: [dik.demon@mail.ru](mailto:dik.demon@mail.ru)
- GitHub: [github.com/Dmitriy-py](https://github.com/Dmitriy-py)
- Локация: Тамбов, Россия
- Формат работы: удалённо / гибрид / релокация по договорённости

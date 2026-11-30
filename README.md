# РЕЗЮМЕ

# Дмитрий Климов — DevOps Engineer

📍 Тамбов, Россия · Готов к удалённой работе / гибридному формату / релокации по договорённости  
📧 Email: [dik.demon@mail.ru](mailto:dik.demon@mail.ru)  
💬 Telegram: [@dmitriyklimo](https://t.me/dmitriyklimo)  
🐙 GitHub: [github.com/Dmitriy-py](https://github.com/Dmitriy-py)  

---

## 👨‍💻 Профессиональный профиль

DevOps-инженер с практическим опытом создания лабораторной инфраструктуры, автоматизации CI/CD, контейнеризации приложений и работы с Kubernetes.

Работаю с Linux, GitLab CI/CD, GitHub Actions, Podman, Docker, Docker Compose, Kubernetes, K3s, Terraform, Ansible, Argo CD, Prometheus и Grafana. Развиваю проекты полного цикла: от настройки серверов и виртуализации до сборки OCI-образов, публикации в Registry и автоматического развёртывания сервисов.

Инженерный бэкграунд в КИПиА помогает системно подходить к диагностике инцидентов, поиску первопричин проблем и документированию технических решений.

---

## 🛠️ Технические навыки

### Git и CI/CD

- Git: ветвление, merge, rebase, cherry-pick, разрешение конфликтов.
- GitLab Self-Managed, GitLab CI/CD, GitHub, GitHub Actions.
- Построение CI/CD-пайплайнов: `cleanup` → `build` → `push` → `deploy`.
- GitLab Runner с Shell Executor.
- GitFlow и Trunk-Based Development.
- Semantic Versioning.

### Контейнеризация и OCI Registry

- Podman, Docker, Docker Compose.
- Rootless-контейнеры и изоляция сервисов по системным пользователям.
- Dockerfile / Containerfile.
- Multi-stage builds.
- OCI/Docker Registry.
- Сборка, тегирование и публикация контейнерных образов.
- Локальный insecure OCI Registry.
- Настройка получения OCI-образов Kubernetes/K3s из локального Registry.
- Диагностика и очистка Podman build-кэша.

### Kubernetes и GitOps

- Kubernetes, K3s.
- Deployment, Pod, Service, Namespace, NodePort.
- PersistentVolumeClaim, StorageClass, ConfigMap, Secret.
- Requests/Limits.
- Диагностика состояний `Pending`, `CrashLoopBackOff`, Kubernetes Events и логов Pod.
- Работа с Kubernetes API через Python Kubernetes Client.
- Helm: установка и настройка приложений.
- Argo CD и GitOps-подход к развёртыванию приложений.
- Nginx Ingress Controller.

### IaC и автоматизация

- Terraform: создание инфраструктуры в Yandex Cloud.
- Ansible: inventory, playbooks, roles.
- Kubespray: развертывание Kubernetes-кластера.
- Bash-скрипты для автоматизации задач.
- Python для автоматизации и интеграции с API.
- YAML-манифесты Kubernetes и GitLab CI/CD.

### Мониторинг и логирование

- Prometheus и Grafana.
- cAdvisor.
- Kubernetes Metrics API (`metrics.k8s.io`).
- Метрики CPU/RAM Kubernetes Pods.
- Loki / Promtail.
- Анализ логов контейнеров и Kubernetes Events.

### Linux, сети и базы данных

- Linux: Debian, Ubuntu Server, AlmaLinux, CentOS.
- TCP/IP, DNS, HTTP/HTTPS.
- Nginx, reverse proxy.
- WireGuard VPN.
- PostgreSQL, MySQL, Redis.
- Базовое знакомство с RabbitMQ и ClickHouse.

---

## 🚀 Ключевые проекты

## DevFlow Control Plane

**Web-панель управления и мониторинга Kubernetes/K3s-кластера.**

Разработал и развернул DevFlow Control Plane — web-приложение для мониторинга Kubernetes-кластера и запуска типовых сервисов через интерфейс.

### Реализованный функционал

- Backend на FastAPI.
- Frontend на React и TypeScript.
- Авторизация пользователей.
- Хранение подключений к Kubernetes-кластерам.
- Подключение к Kubernetes API через kubeconfig.
- Просмотр списка Pods, Namespaces и Services.
- Просмотр логов конкретного Pod.
- Просмотр Kubernetes Events.
- Отображение статусов Pods.
- Отображение Node, Pod IP и количества рестартов контейнеров.
- Отображение CPU/RAM-метрик через Kubernetes Metrics API.
- Графики потребления CPU и RAM.
- Управление количеством реплик Deployment.
- Удаление Deployment и Service через интерфейс.
- Создание Namespace через web-интерфейс.
- Quick Templates для подготовки развёртывания:
  - Nginx;
  - Redis;
  - PostgreSQL;
  - MongoDB;
  - Python.
- Создание Kubernetes ресурсов:
  - Deployment;
  - Service;
  - PersistentVolumeClaim;
  - Resource Requests/Limits.
- Доступ к развёрнутым приложениям через NodePort.
- Полный цикл развёртывания Nginx в K3s протестирован:
  создание PersistentVolumeClaim, Deployment и Service, назначение NodePort,
  запуск Pod на worker-ноде и открытие приложения в браузере.

### CI/CD и доставка приложения

- GitLab CI/CD pipeline.
- GitLab Runner с Shell Executor и Podman.
- Реализована отдельная CI-стадия очистки неиспользуемого Podman build-кэша для контроля потребления дискового пространства GitLab Runner.
- Сборка backend OCI-образа через Podman.
- Сборка frontend OCI-образа через Podman.
- Публикация образов в локальный OCI Registry.
- Автоматический деплой backend и frontend после успешной сборки.
- Backend и frontend запускаются в отдельных rootless-окружениях.
- Backend и frontend работают от отдельных системных пользователей.
- При деплое используется `--pull=always`.

### Стек

`Python` · `FastAPI` · `React` · `TypeScript` · `PostgreSQL` · `Kubernetes` · `K3s` · `Podman` · `GitLab CI/CD` · `OCI Registry` · `Prometheus Metrics API`

---

## Домашняя DevOps-лаборатория

**Лабораторная инфраструктура для практики CI/CD, контейнеризации, Kubernetes и GitOps.**

Спроектировал и поддерживаю собственную DevOps-лабораторию на базе Proxmox, Linux-серверов и Kubernetes.

### Реализованная инфраструктура

- Сервер виртуализации Proxmox.
- Виртуальные машины и контейнеры для сервисов лаборатории.
- K3s-кластер из master- и worker-ноды.
- GitLab Self-Managed.
- GitLab Runner с Shell Executor.
- Локальный OCI/Docker Registry.
- Rootless Podman-окружения.
- Изолированный запуск сервисов от системных пользователей.
- Frontend и backend DevFlow запускаются отдельно.
- Argo CD для GitOps-развёртываний.
- Работа с Kubernetes StorageClass и PersistentVolumeClaim.
- Настройка NodePort-доступа к Kubernetes-сервисам.
- Мониторинг и диагностика Kubernetes Pods.
- Мониторинг CPU/RAM Kubernetes Pods через Metrics API.
- Управление build-кэшем Podman при ограниченном дисковом пространстве.

### Стек

`Proxmox` · `AlmaLinux` · `Ubuntu Server` · `K3s` · `Kubernetes` · `GitLab` · `GitLab CI/CD` · `Podman` · `Argo CD` · `Nginx` · `Prometheus` · `Grafana`

---

## Дипломный проект: Infrastructure as Code, Kubernetes и Observability в Yandex Cloud

**Репозиторий:**  
[github.com/Dmitriy-py/Graduation-project](https://github.com/Dmitriy-py/Graduation-project)

Спроектировал и развернул Kubernetes-инфраструктуру в Yandex Cloud с применением Infrastructure as Code, Configuration as Code, CI/CD и стека наблюдаемости.

### Реализовано

- Создание облачной инфраструктуры в Yandex Cloud через Terraform:
  - VPC;
  - master/control-plane node;
  - worker-ноды Kubernetes.
- Развёртывание Kubernetes-кластера через Kubespray и Ansible.
- Настройка containerd как container runtime.
- Настройка Calico CNI для сетевого взаимодействия Kubernetes-кластера.
- Развёртывание Nginx Ingress Controller.
- Настройка внешнего доступа к сервисам через Ingress и NodePort.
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

## 🎓 Образование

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

### Инженер КИПиА

Техническое образование в области автоматизации, контроля технологических процессов и диагностики сложных инженерных систем.

---

## 📌 Дополнительная информация

- Ответственно подхожу к диагностике инцидентов.
- Умею искать первопричины технических проблем.
- Документирую настройки и инфраструктурные решения.
- Имею практический опыт работы с Linux-консолью.
- Понимаю основы Agile-подходов и командной разработки.
- Русский язык — родной.
- Английский — чтение технической документации и базовое профессиональное общение.

---

## 🎯 Целевые позиции

Рассматриваю позиции:

- Junior DevOps Engineer;
- DevOps Engineer;
- Cloud / Infrastructure Engineer;
- Linux System Administrator с развитием в DevOps;
- SRE Intern / Junior SRE.

Готов развиваться в production-инфраструктуре, работать с Linux, CI/CD, контейнеризацией, Kubernetes, IaC и мониторингом.

---

## 📫 Контакты

- Telegram: [@dmitriyklimo](https://t.me/dmitriyklimo)
- Email: [dik.demon@mail.ru](mailto:dik.demon@mail.ru)
- GitHub: [github.com/Dmitriy-py](https://github.com/Dmitriy-py)
- Локация: Тамбов, Россия
- Формат работы: удалённо / гибрид / релокация по договорённости

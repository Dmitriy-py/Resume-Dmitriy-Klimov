# РЕЗЮМЕ

# Дмитрий Климов — DevOps Engineer

📍 Тамбов, Россия · Готов к удалённой работе  
📧 Email: [dik.demon@mail.ru](mailto:dik.demon@mail.ru)  
💬 Telegram: [@dmitriyklimo](https://t.me/dmitriyklimo)  
🐙 GitHub: [Dmitriy-py](https://github.com/Dmitriy-py)  

---

## 👨‍💻 Профессиональный профиль

DevOps-инженер с практическим опытом создания лабораторной инфраструктуры, автоматизации CI/CD, контейнеризации приложений и работы с Kubernetes.

Работаю с Linux, GitLab CI/CD, Podman, Docker, Kubernetes/K3s, Terraform, Ansible, Argo CD, Prometheus и Grafana. Развиваю проекты полного цикла: от настройки серверов и виртуализации до сборки OCI-образов, публикации в Registry и автоматического развёртывания сервисов.

Инженерный бэкграунд в КИПиА помогает системно подходить к диагностике инцидентов, поиску первопричин проблем и документированию технических решений.

---

## 🛠️ Технические навыки

### Git и CI/CD

- Git: ветвление, merge, rebase, cherry-pick, разрешение конфликтов.
- GitLab Self-Managed, GitLab CI/CD, GitHub, GitHub Actions.
- Построение CI/CD-пайплайнов: `cleanup` → `build` → `push` → `deploy`.
- Работа с GitFlow и Trunk-Based Development.
- Semantic Versioning.
- GitLab Runner с Shell Executor.

### Контейнеризация и OCI Registry

- Podman, Docker, Docker Compose.
- Rootless-контейнеры и изоляция сервисов по системным пользователям.
- Dockerfile / Containerfile.
- Multi-stage builds.
- OCI/Docker Registry.
- Сборка, тегирование и публикация контейнерных образов.
- Работа с локальным insecure Registry.
- Настройка получения OCI-образов Kubernetes/K3s из локального Registry.
- Диагностика и очистка Podman build-кэша.

### Kubernetes и GitOps

- Kubernetes, K3s.
- Deployment, Pod, Service, Namespace, NodePort.
- PersistentVolumeClaim, StorageClass, ConfigMap, Secret.
- Resource Requests и Limits.
- Диагностика `Pending`, `CrashLoopBackOff`, Events и логов Pod.
- Работа с Kubernetes API через Python Kubernetes Client.
- Helm: установка и настройка приложений.
- Argo CD и GitOps-подход к развёртыванию приложений.
- Nginx Ingress.

### IaC и автоматизация

- Terraform: инфраструктура в Yandex Cloud.
- Ansible: inventory, playbooks, roles.
- Bash-скрипты для автоматизации задач.
- Python для автоматизации и интеграции с API.
- YAML-манифесты Kubernetes и GitLab CI/CD.

### Мониторинг и логирование

- Prometheus и Grafana.
- cAdvisor.
- Kubernetes Metrics API (`metrics.k8s.io`).
- Метрики CPU/RAM для Kubernetes Pods.
- Loki / Promtail — базовый практический опыт.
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
- Quick Templates для развёртывания:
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
- Успешный деплой Nginx в K3s и проверка доступа через браузер.

### CI/CD и доставка приложения

- GitLab CI/CD pipeline.
- Автоматическая очистка неиспользуемого Podman build-кэша.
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

## Дипломный проект: Infrastructure as Code и CI/CD в Yandex Cloud

Развернул инфраструктуру и автоматизированный процесс поставки приложения в облачной среде.

### Реализовано

- Создание инфраструктуры в Yandex Cloud через Terraform.
- Настройка серверов и сервисов через Ansible.
- Развёртывание Kubernetes-окружения.
- Контейнеризация приложения.
- Настройка CI/CD pipeline.
- Работа с облачной сетью и виртуальными машинами.
- Настройка мониторинга.
- Документирование инфраструктурных решений.

### Стек

`Yandex Cloud` · `Terraform` · `Ansible` · `Kubernetes` · `Docker` · `GitHub Actions` · `Prometheus` · `Grafana`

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

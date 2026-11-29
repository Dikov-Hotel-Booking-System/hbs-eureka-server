# 🚀 Hbs-eureka-server

> Реестр сервисов Hotel Booking System

---

## 📌 Описание

Сервисы регистрируются в Eureka и находят через неё адреса друг друга.

---

## 📘 Документация по процессам

- ### [GitHub Flow](docs/github_flow.md)

---

## 🛠️ Стек технологий

- ☕ Java 21 (язык разработки)
- 🌱 Spring Boot 4.1.2 (основа приложения)
- 🔎 Spring Cloud 2025.1.4 и Eureka Server (реестр сервисов)
- 🐘 Gradle 9.5.1 с Kotlin DSL (сборка)
- 🐳 Docker и GitHub Actions (сборка образа и CI)

---

## 🚀 Локальный запуск

Установить JDK 21 и выполнить команду из корня проекта.

```powershell
.\gradlew.bat bootRun
```

---

## 🔗 Полезные ссылки

| Ссылка | Примечание |
|--------|------------|
| [Репозиторий](https://github.com/Dikov-Hotel-Booking-System/hbs-eureka-server) | Исходный код сервиса |
| [GitHub Actions](https://github.com/Dikov-Hotel-Booking-System/hbs-eureka-server/actions) | Запуски CI |
| [Eureka](http://localhost:8761/) | Открывать после локального запуска сервиса |

---
title: "Инструменты тестирования запросов"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/instrumenty-testirovaniya-zaprosov/"
indexed_for_agents: true
section: "Инструменты тестирования запросов"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Инструменты тестирования запросов

Тестирование REST API BPMSoft (DataService, OData 3/4, WCF-сервисы) с помощью HTTP-клиентов.

Общий порядок: аутентификация (`AuthService.svc/Login`) → получение CSRF-токена (`BPMCSRF`) → запросы к API с cookies и заголовком `BPMCSRF`.

- [Postman](instrumenty-testirovaniya-zaprosov/postman.md) — настройка Postman для работы с BPMSoft.
- [Выполнение запроса с авторизацией вручную](instrumenty-testirovaniya-zaprosov/vypolnit-zapros-v-postman-s-avtorizatsiey-vruchnuyu.md) — пошаговая авторизация, CSRF, отправка запросов.
- [Коллекции запросов](instrumenty-testirovaniya-zaprosov/vypolnit-kollektsiyu-zaprosov-k-sisteme-v-postman.md) — автоматизация тестирования через Postman Collection Runner.

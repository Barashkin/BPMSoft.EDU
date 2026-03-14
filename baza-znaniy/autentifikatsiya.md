---
title: "Аутентификация"
source_url: "https://edu.bpmsoft.ru/baza-znaniy/autentifikatsiya/"
indexed_for_agents: true
section: "Аутентификация"
---
***База знаний***


[↑ К оглавлению](../INDEX.md)

# Аутентификация

Программная аутентификация для интеграции внешних приложений с BPMSoft. Endpoint — `AuthService.svc/Login`. Поддерживаемые механизмы: Forms Authentication, Windows Authentication, LDAP.

Процесс: HTTP POST на `AuthService.svc/Login` → получение cookies (`.ASPXAUTH`, `BPMCSRF`) → использование cookies и CSRF-токена в последующих запросах к DataService / OData / REST.

- [Реализация аутентификации на C#](autentifikatsiya/realizovat-autentifikatsiyu-na-c.md) — Forms-аутентификация из консольного приложения, работа с `CookieContainer`, обработка ответов.

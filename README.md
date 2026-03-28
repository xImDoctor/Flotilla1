# 🚢 Flotilla - Морской бой

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4.svg)](https://developer.android.com/jetpack/compose)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-29-orange.svg)](https://developer.android.com/studio/releases/platforms)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

Проект по реализации классической игры **Морской бой** с современными нововведениями, реализуемый для мобильных устройств в `Android Studio` на `Kotlin`.

> `Текущее состояние`: **v0.12.0b (Gameplay update) released!**, подробнее см. в [Roadmap](#%EF%B8%8F-roadmap).

> `Замечание`: сервер/бэкенд *Flotilla* **пока выключен**, он, как и приложение, сейчас - в доработке, однако в игре по-прежнему доступна одиночная игра против трёх режимов ИИ, частичная английская локализация, логин/аутентификация по устройству с синхронизацией ваших игровых предпочтений и настроек, статистика игры против ИИ, напротив, локальна и сотрётся в случае переустановки игры.

---

## Содержание

- [О проекте](#-о-проекте)
- [Состояние проекта](#-состояние-проекта)
- [Roadmap](#%EF%B8%8F-roadmap)
- [Вклад в проект](#-вклад-в-проект)
- [Лицензия](#-лицензия)
- [Автор](#%E2%80%8D-автор)
  
---

## 🎯 О проекте

**Flotilla** - это учебный проект мобильной игры "Морской бой", разрабатываемый в рамках дисциплины "Разработка мобильных приложений".

---

## 🗺️ Roadmap

### Фаза 1: MVP
- [x] Настройка проекта
- [x] Git и безопасность
- [x] Базовая структура пакетов
- [x] Навигация между экранами
- [x] UI каркас всех экранов c `Jetpack Compose`
- [x] Firebase интеграция
- [x] DI контейнер
- [x] Репозитории (User, Settings)
- [x] Экран регистрации пользователя
- [x] Защита от скриншотов
- [x] **Игровая логика (оффлайн)**
- [x] **UI расстановки кораблей**
- [x] **Простой AI** *(и не только =D )*

### Фаза 2: Онлайн режим
- [x] Интеграция БД
- [x] Модели для онлайн игры
- [x] Матчмейкинг система
  - [x] Очередь поиска игры
  - [x] Подбор соперника
  - [x] Создание игровой комнаты
- [x] Синхронизация игрового состояния
- [x] Обработка отключений

### Фаза 3: Полировка
- [x] Анимации
- [x] Звуки
- [x] Статистика
- [ ] Push-уведомления
- [x] Настройки

### Будущие улучшения
- [ ] Чат в игре
- [ ] Скины для кораблей
- [ ] Игра по локальной сети (WiFi)
- [ ] Рекламная интеграция
- [ ] Достижения

---

## 🤝 Вклад в проект

Проект открыт для предложений и улучшений!

- [Issue Tracker](https://github.com/xImDoctor/Flotilla/issues)
- [Pull Requests](https://github.com/xImDoctor/Flotilla/pulls)
- [Discussions](https://github.com/xImDoctor/Flotilla/discussions)

---

## 📄 Лицензия

Придерживаемся `GPLv3`.

---

## 👨‍💻 Автор

**ImDoctor**

- GitHub: [@xImDoctor](https://github.com/XImDoctor)
- Email: andrew@imdoc.ru

Автор фоновой музыки и лицензия указаны в соответствии с актуальной версией приложения во вкладке **Об игре** настроек приложения.

---

<div align="center">
  <strong>⚓ Сделано с ❤️ в рамках изучения Android разработки</strong>
</div>

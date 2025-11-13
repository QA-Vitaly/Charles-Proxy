# 🔍 Charles Proxy для тестировщика

## 📋 О проекте
Практическое освоение Charles Proxy для тестирования веб- и мобильных приложений. Инструмент позволяет перехватывать, анализировать и модифицировать HTTP/HTTPS трафик между клиентом и сервером.

## 🎯 Зачем тестировщику Charles Proxy?
- **Отладка сетевых запросов** и ответов
- **Модификация данных** на лету
- **Тестирование API** и валидация JSON/XML
- **Эмуляция различных сетевых условий**
- **Тестирование безопасности** приложения

## 🛠️ Технологии и инструменты
![Charles Proxy](https://img.shields.io/badge/Charles_Proxy-8CC4FF?style=for-the-badge&logo=charles&logoColor=white)
![Google Chrome](https://img.shields.io/badge/Google_Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![HTTPS](https://img.shields.io/badge/HTTPS-009688?style=for-the-badge&logo=https&logoColor=white)

## 📊 Ключевые результаты
- ✅ **5+ функций** Charles Proxy освоено на практике
- ✅ **6 тестовых сценариев** выполнено
- ✅ **2 платформы** протестировано (Desktop + Mobile)

### 🎛️ Освоенные функции:
- ✅ **Breakpoints** - перехват и модификация запросов
- ✅ **Blocklist** - блокировка конкретных ресурсов
- ✅ **Map Remote** - перенаправление запросов
- ✅ **Rewrite** - динамическое изменение данных
- ✅ **Map Local** - подмена ответов локальными файлами

---

## 💻 Задачи для настольного компьютера  
*(Windows 11, Google Chrome)*

### 🎯 Задача 1: Изменение количества товаров в корзине
- **Цель:** Изменить количество товаров с "2" на "500" в запросе к серверу
- **Решение:** Использование **Breakpoints**
- **Результат:** [Видео выполнения](https://drive.google.com/file/d/1qkpcfJ6EzG3K6GZ5SBvAbh3Q7QdgTOa2/view?usp=drive_link)

### 🚫 Задача 2: Эмуляция ошибки 403 Forbidden
- **Цель:** Сервер возвращает статус 403 только для целевого приложения
- **Решение:** Настройка **Blocklist**
- **Результат:** [Видео выполнения](https://drive.google.com/file/d/1WPiu4Aze01PGKUJNWkOYn21iR36EbMsM/view?usp=drive_link)

### 🔄 Задача 3: Перенаправление на другое окружение
- **Цель:** Перенаправить запрос с главной страницы на страницу контактов
- **Решение:** Использование **Map Remote**
- **Результат:** [Видео выполнения](https://drive.google.com/file/d/1A7xWXhCkZ9GT4TUM8QDQmDOdbnKdR6A0/view?usp=drive_link)

---

## 📱 Задачи для смартфона  
*(Android Studio, Pixel 9 Pro Fold, Android 16, Chrome)*

### ✏️ Задача 1: Модификация запроса на удаление товара
- **Цель:** Удалить другой товар вместо выбранного через изменение запроса
- **Решение:** Настройка **Rewrite**
- **Результат:** [Видео выполнения](https://drive.google.com/file/d/1opU45RS_4LqPIFLX0zpCLYQx6yh6fAB-/view?usp=drive_link)

### 🖼️ Задача 2: Подмена контента на произвольную картинку
- **Цель:** Пользователь видит другую картинку вместо оригинальной
- **Решение:** Использование **Map Local**
- **Результат:** [Видео выполнения](https://drive.google.com/file/d/19bzRMZN6T3Iiykh-tSJ9SocrvpGpxYoT/view?usp=drive_link)

### 📄 Задача 3: Перехват HTTPS-запроса с мобильного устройства
- **Цель:** Продемонстрировать перехваченный запрос с User-Agent мобильного устройства
- **Решение:** Настройка SSL проксирования
- **Результат:** [Скриншот HTTPS-запроса](https://drive.google.com/file/d/12O6xL1J9JutpSiG7tlMesuPlaNDDl_3a/view?usp=drive_link)

---

## 💡 Выводы
Освоены ключевые функции Charles Proxy для тестирования клиент-серверного взаимодействия на разных платформах. Полученные навыки позволяют эффективно тестировать API, модифицировать данные и эмулировать различные сценарии работы приложения.


## 🔗 Связанные проекты

### 📱 Полный цикл тестирования:
- [🛒 Тестирование интернет-магазина](https://github.com/QA-Vitaly/web_testing)
- [🌐 API тестирование](https://github.com/QA-Vitaly/api_testing)
- [🐬 Тестирование БД](https://github.com/QA-Vitaly/MySQL)
- [🔍 Charles Proxy](https://github.com/QA-Vitaly/Charles-Proxy) - этот проект

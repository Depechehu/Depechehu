<div align="center">
  <img src="assets/banner.png" alt="Depechehu — цветущие ветви на фоне чёрного ночного неба" width="100%">
</div>

<div align="center">

[![CI ru-validators](https://github.com/Depechehu/ru-validators/actions/workflows/ci.yml/badge.svg)](https://github.com/Depechehu/ru-validators/actions/workflows/ci.yml)
[![CI karmanny-nabor](https://github.com/Depechehu/karmanny-nabor/actions/workflows/ci.yml/badge.svg)](https://github.com/Depechehu/karmanny-nabor/actions/workflows/ci.yml)
[![CI sravnenie-tekstov](https://github.com/Depechehu/sravnenie-tekstov/actions/workflows/ci.yml/badge.svg)](https://github.com/Depechehu/sravnenie-tekstov/actions/workflows/ci.yml)

</div>

## Привет! Это Depechehu

Делаю небольшие инструменты, которые **работают без сервера, без регистрации и без слежки**. Открыл файл — и всё работает: на телефоне, на флешке, в поезде без интернета.

## Проекты

| Проект | Что это | Как открыть |
| --- | --- | --- |
| **[ru-validators](https://github.com/Depechehu/ru-validators)** | Проверка российских реквизитов по контрольным суммам: ИНН, ОГРН/ОГРНИП, СНИЛС, БИК, расчётный счёт. Веб-страница, CLI и библиотека без зависимостей | [web/index.html](https://github.com/Depechehu/ru-validators/blob/main/web/index.html) |
| **Конструктор обращений** | Заявления, претензии и жалобы по российским законам: 9 шаблонов, встроенная проверка ИНН/ОГРН адресата, копирование, `.txt`, `.doc`, печать | [web/obrashcheniya.html](https://github.com/Depechehu/ru-validators/blob/main/web/obrashcheniya.html) |
| **[karmanny-nabor](https://github.com/Depechehu/karmanny-nabor)** | Карманный набор на каждый день: пароли, даты, конвертер единиц, проценты и НДС, заметки | [index.html](https://github.com/Depechehu/karmanny-nabor/blob/main/index.html) |
| **[sravnenie-tekstov](https://github.com/Depechehu/sravnenie-tekstov)** | Сравнение текстов офлайн: покажет, что изменилось между двумя версиями — построчно и по словам, unified `.diff`, печать | [index.html](https://github.com/Depechehu/sravnenie-tekstov/blob/main/index.html) |

## Принципы

- **Один файл.** Каждый инструмент — автономный HTML-файл, который открывается двойным щелчком.
- **Ноль зависимостей.** Никаких npm-пакетов, сборщиков и внешних шрифтов.
- **Ноль сетевых запросов.** Всё считается в браузере; введённые данные никуда не отправляются.
- **Честные ограничения.** Валидатор проверяет контрольные суммы, а не существование ИНН в реестре; конструктор — шаблон, а не юридическая консультация.

## Как воспользоваться

1. Откройте репозиторий проекта.
2. Скачайте нужный HTML-файл (кнопка **Raw → Сохранить как…** или `git clone`).
3. Откройте его в браузере. Интернет не нужен.

## Для разработчиков

Во всех репозиториях есть тесты (`node --test`) и CI на Node 20, 22 и 24. Логика вынесена в UMD-ядро (`<script id="core">` в HTML или отдельный модуль), поэтому её можно проверять из Node.js.

```powershell
git clone https://github.com/Depechehu/ru-validators
cd ru-validators
node --test
node scripts/build-web.js --check
```

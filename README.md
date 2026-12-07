# IsAPI
# Wiki-Campus — мобильный справочник для колледжа

Приложение для быстрого поиска справочной информации в Википедии (русский раздел):
рефераты, подготовка к семинарам, справка для докладов и учебных поездок.

## Выбранный API
- Сервис: MediaWiki API русского раздела Википедии (Wikimedia Foundation)
- Документация: https://www.mediawiki.org/wiki/API:Main_page (RU: https://ru.wikipedia.org/w/api.php)
- Базовый URL: https://ru.wikipedia.org/w/api.php
- Формат: JSON (параметр format=json, formatversion=2)
- Протокол: HTTPS
- Авторизация: не требуется
- Ключ API: не требуется (учётные данные не используются)
- Условия использования: бесплатное использование, контент под лицензией CC BY-SA 4.0.
  При демонстрации указываем источник данных — Википедия.
- Ограничения запросов: без ключа и квот; сервис просит соблюдать разумную частоту
  запросов (см. https://www.mediawiki.org/wiki/API:Etiquette). Для учебного проекта
  лимитов достаточно.

## Выбранные методы
1. `action=query&list=search&srsearch=...` — поиск статей по строке (список результатов).
2. (Спринт 2) `action=query&prop=extracts|pageimages&...` — подробные сведения о статье
   по её pageid (второй связанный запрос).

## Пример ответа поиска (formatversion=2)
{
  "batchcomplete": true,
  "query": {
    "searchinfo": { "totalhits": 5, "suggestion": null },
    "search": [
      {
        "ns": 0,
        "title": "Кот",
        "pageid": 3429,
        "size": 62080,
        "wordcount": 6487,
        "snippet": "<span class=\"searchmatch\">Кот</span> — домашнее животное…",
        "timestamp": "2025-11-30T21:14:05Z"
      }
    ]
  }
}

## Резервный вариант демонстрации
Заранее сохранённые примеры ответов API (fixture-файлы в resources), которые
подставляются в репозиторий, если основной сервис долго недоступен. Резерв
используется только при недоступности API.

## Правило актуальности кэша
(будет зафиксировано в спринте 2) — данные кэша считаются актуальными 24 часа,
после этого отображается признак «данные устарели».

## Стек
Kotlin, Jetpack Compose, Material 3, Navigation Compose, ViewModel + StateFlow,
Retrofit + kotlinx.serialization. Room и ConnectivityManager — в спринтах 2–3.

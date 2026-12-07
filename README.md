# IsAPI
## IsAPI — справочник, с локальном сохраненнием 

Приложение для быстрого поиска справочной информации в Википедии:
справка для докладов и учебных поездок.

## Выбранный API
- Формат: JSON
- Протокол: HTTPS
- Авторизация: не требуется
- Ключ API: не требуется
- Ограничения запросов: без ключа и квот; сервис просит соблюдать разумную частоту
  запросов (см. https://www.mediawiki.org/wiki/API:Etiquette). Для учебного проекта
  лимитов достаточно.

## Стек
Kotlin, Jetpack Compose, Material 3, Navigation Compose, ViewModel + StateFlow,
Retrofit + kotlinx.serialization. Room и ConnectivityManager

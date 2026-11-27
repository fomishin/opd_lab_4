# Changelog

## [gameplay_features] — Junior

- Инициализирован субмодуль `ContentSharedAssets` и активированы локальные хуки `.githooks`.
- Добавлена документация по устройству прототипа `InteractiveCoinSystem` (`docs/project_overview.md`).
- На уровень `ExampleLevel` добавлены новые геймплейные объекты (блоки):
  - интерактивные блоки, из которых можно выбивать монеты;
  - разрушаемые (разбиваемые) блоки.
- За счёт режима World Partition + One File Per Actor (OFPA) изменения затронули только отдельные файлы акторов в `Content/__ExternalActors__/InteractiveCoinSystem/Maps/ExampleLevel/` (добавлено 8, изменено 2, удалён 1 файл), без конфликтующих правок самого `ExampleLevel.umap`.

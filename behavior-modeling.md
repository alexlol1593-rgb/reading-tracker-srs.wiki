# Моделирование поведения системы «Трекер чтения»

Лабораторная работа №5. Цель — описать, как пользователь взаимодействует с приложением (Use Case), и порядок выполнения ключевых сценариев (диаграммы последовательности).

## 1. Границы системы и актор

**Пользователь** — единственный внешний актор. Он управляет личным списком книг, статусами и прогрессом чтения, рецензиями и оценками.

В текущем прототипе данные хранятся в `localStorage`. Оно находится внутри границ системы и не является отдельным актором. Нормализованная SQLite-схема из лабораторной работы №4 описывает будущее хранилище, но пока не подключена к HTML/CSS/JS-прототипу.

## 2. Use Case диаграмма

![Use Case диаграмма](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/use_case/use_case_diagram.png)

[Открыть SVG](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/use_case/use_case_diagram.svg) · [Исходник PlantUML](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/use_case/use_case_diagram.puml)

Основные варианты использования:

- добавить или удалить книгу;
- изменить статус чтения;
- обновить текущую страницу и рассчитать прогресс;
- добавить, изменить или удалить рецензию и оценку;
- просмотреть список книг;
- искать книги по названию или автору;
- фильтровать книги по статусу;
- сортировать список по названию, автору или прогрессу.

Связь **include** обозначает обязательное действие внутри сценария: например, проверку данных и сохранение. Связь **extend** обозначает необязательное расширение: поиск, фильтрацию и сортировку при просмотре списка.

## 3. Диаграммы последовательности

### 3.1. Добавление книги

![Добавление книги](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/add_book_sequence.png)

Сценарий содержит два пути. Если обязательные поля пусты или число страниц некорректно, пользователь получает ошибку. Если данные корректны, создаётся книга со статусом «Запланировано» и нулевым прогрессом, массив сохраняется в `localStorage`, а список обновляется.

[SVG](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/add_book_sequence.svg) · [PlantUML](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/behavior/sequence/add_book_sequence.puml)

### 3.2. Обновление прогресса чтения

![Обновление прогресса](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/update_progress_sequence.png)

Приложение проверяет, что текущая страница — целое число от 0 до `totalPages`. После успешной проверки значение сохраняется, вычисляется процент `round(currentPage / totalPages × 100)` и заново отображаются шкала и число оставшихся страниц.

[SVG](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/update_progress_sequence.svg) · [PlantUML](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/behavior/sequence/update_progress_sequence.puml)

### 3.3. Сохранение рецензии и оценки

![Сохранение рецензии](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/save_review_sequence.png)

Приложение находит книгу, получает текст рецензии и оценку из полей карточки, обновляет объект книги и сохраняет данные. Оценка может быть числом от 1 до 5 или отсутствовать (`null`).

[SVG](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/save_review_sequence.svg) · [PlantUML](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/behavior/sequence/save_review_sequence.puml)

### 3.4. Поиск, фильтрация и сортировка

![Поиск, фильтрация и сортировка](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/search_filter_sort_sequence.png)

При каждом событии `input` или `change` приложение заново отбирает книги по поисковому запросу и статусу, сортирует их и обновляет список. Отдельно показаны случаи пустого исходного списка и отсутствия совпадений.

[SVG](https://raw.githubusercontent.com/alexlol1593-rgb/reading-tracker-srs/main/docs/behavior/sequence/search_filter_sort_sequence.svg) · [PlantUML](https://github.com/alexlol1593-rgb/reading-tracker-srs/blob/main/docs/behavior/sequence/search_filter_sort_sequence.puml)

## 4. Артефакты в репозитории

- `docs/use_case/` — Use Case диаграмма в форматах PUML, PNG и SVG;
- `docs/behavior/sequence/` — четыре диаграммы последовательности в форматах PUML, PNG и SVG;
- `docs/behavior/README.md` — описание акторов, вариантов использования и сценариев.

Диаграммы созданы в **PlantUML**, поэтому их можно изменять как текст и повторно экспортировать без ручной перерисовки.

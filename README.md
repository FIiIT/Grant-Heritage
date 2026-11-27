# Heritage — языки народов Дагестана

Дагестанский аналог Duolingo: платформа для изучения языков народов Дагестана
(аварский, даргинский, лезгинский, кумыкский, лакский, табасаранский и другие).

Проект создаётся в рамках гранта ДГУ по теме «Языки народов Дагестана».

## Стек

- [Vite](https://vite.dev/) 8 — сборка и dev-сервер
- [React](https://react.dev/) 19 — UI
- JavaScript (без TypeScript)
- [oxlint](https://oxc.rs/docs/guide/usage/linter.html) — линтер

## Быстрый старт

```bash
npm install
npm run dev      # dev-сервер на http://localhost:5173
npm run build    # production-сборка в dist/
npm run preview  # локальный просмотр собранной версии
npm run lint     # проверка кода линтером
```

## Структура

```
public/          статические файлы (favicon и т.п.)
src/
  main.jsx       точка входа React
  App.jsx        корневой компонент
  assets/        картинки, иконки, стили
index.html       HTML-шаблон Vite
vite.config.js   конфигурация Vite
```

## План развития (черновик)

- [ ] Выбор языка обучения
- [ ] Дерево уроков по уровням (A0 → A1 → A2)
- [ ] Упражнения: перевод, аудирование, сопоставление слов
- [ ] Система мотивации: streak, очки, ежедневная цель
- [ ] Аудио от носителей языка
- [ ] Профиль пользователя и прогресс

## Как участвовать

1. `git clone https://github.com/FIiIT/Grant-Heritage.git`
2. Создайте ветку: `git checkout -b feature/название-задачи`
3. Коммит и push, затем Pull Request в `main`

## Заметка по окружению (Windows)

Git в PATH может отсутствовать — используйте git из GitHub Desktop:
`C:\Users\MSI\AppData\Local\GitHubDesktop\app-3.6.3\resources\app\git\cmd\git.exe`

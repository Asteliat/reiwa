# HANDOFF — экран входа веб-кабинета (документ для ИИ-агента)

Кому: следующему ИИ-агенту, который продолжит работу с этим репозиторием.
Что это: состояние среза, что и зачем изменено, как проверить, собрать и выложить,
на каких граблях уже потрачено время. Читать целиком (~10 минут) до первой правки.

Не менять «вкусовые» решения из §3 без явного согласия владельца сервиса: это его
дизайн-решения, а не случайные отличия от upstream.

---

## 1. Что за проект

**reiwa** — stateless edge/BFF для пользовательской части сервиса подписок:
Telegram-бот, Mini App и веб-кабинет в одном образе. Бизнес-данных не хранит:
каждый запрос проксируется в отдельную админ-панель (**rezeis**) по HTTP, своё
состояние держит в Redis (сессии, лимиты, последние копии настроек панели).

Веб-кабинет — React 19 + TypeScript + Vite (React Router 8, TanStack Query, Tailwind 4),
Tailwind-токены и «стеклянная» тема лежат в `web/src/index.css`. Собирается в `web/dist`
и в едином образе попадает в `/app/web`, откуда его отдаёт сам API
(`REIWA_WEB_DIST=/app/web`) — отдельного nginx в проде нет.

Ключевые файлы веба:

| Путь | Что там |
|---|---|
| `web/src/features/auth/sign-in-page.tsx` | вход: стеклянный лист `.entry-panel`, форма, ряд провайдеров, капсула поддержки |
| `web/src/features/auth/register-page.tsx` | регистрация, та же композиция |
| `web/src/features/auth/external-auth-buttons.tsx` | ряд OAuth-чипов + Telegram Login Widget |
| `web/src/features/auth/provider-icons.tsx` | брендовые иконки провайдеров (inline SVG) |
| `web/src/features/support/guest-support-link.tsx` | «написать в поддержку» для гостя |
| `web/src/index.css` | `.entry-panel`, `.support-glass`, `press-*`, водяные знаки, `prefers-reduced-motion` |

Каркас образа — корневой `Dockerfile` (стадии `deps` → `build` → `build-web` →
`prod-deps` → `runtime`); для отдельной раздачи статики есть `web/Dockerfile`
(nginx), в проде он не используется.

---

## 2. Состояние этого среза

- База: **upstream 0.9.7.65** (`319f471`).
- Сверху **три коммита**:
  - `e3c4977` — код: 5 файлов `web/`, +107 / −73 (см. §3);
  - `chore(web)` — только два комментария (имя прежнего лендинга владельца убрано
    из `web/src/index.css` и `web/src/hooks/use-press-tilt.ts`), вывод сборки
    не меняется;
  - `docs` — этот файл.
- Ветка `main`, запушена. Сборка из этой ветки — то, что сейчас работает на сервере
  владельца (бандл `web/dist/assets/index-BfQNyFgR.js`; имя бандла — единственный
  надёжный маркер, что на сервере именно эта сборка).
- На боевом сервере уже стоит **свой образ из этого коммита** (`reiwa:fork-92871bf`),
  а не upstream + скопированные файлы: оба сервиса (`reiwa`, `reiwa-bot`) переключены
  на него, см. §6.
- Не сделано: PR в upstream (§8).

Дальше по тексту «этот репозиторий» = этот срез, «upstream» = `github.com/dizzzable/reiwa`.

---

## 3. Что изменено против upstream и почему

Upstream 0.9.7.65 перенёс к себе почти весь экран входа владельца (стеклянный лист,
`press-*`, водяные знаки, `.support-glass` в CSS, `ProviderIcon`), но не перенёс три
куска. Коммит `e3c4977` возвращает их; ничего другого он не трогает.

| Файл | Что вернули | Зачем |
|---|---|---|
| `web/src/features/auth/external-auth-buttons.tsx` | компонент `ProviderChip`: кольцо в покое не меняется, под курсором/фокусом **всплывает и растёт иконка** (`group-hover:-translate-y-px group-hover:scale-[1.35]`); список провайдеров — всё, что ответил сервер, кроме `TELEGRAM` (а не хардкод-allowlist) | владелец хотел «линзу над иконкой», а не подсвеченную кнопку; allowlist молча скрывал новых провайдеров |
| `web/src/features/auth/provider-icons.tsx` | Yandex / Mail.ru / Telegram — белый глиф на фирменном диске; неизвестный провайдер → `KeyRound`, а не пустая кнопка | ряд должен читаться как брендовые кнопки и не показывать пустой кружок |
| `web/src/features/support/guest-support-link.tsx` | капсула `.support-glass` по ширине подписи, без иконки `LifeBuoy` и без «Нужна помощь?» | «тихий выход» из формы, а не вторая брендовая кнопка на всю ширину |
| `web/src/features/auth/sign-in-page.tsx` | ряд провайдеров и капсула — **внутри** `.entry-panel`, капсула последней | под листом они оказывались на фоне-фотографии оператора и переставали читаться |
| `web/src/features/auth/register-page.tsx` | то же + разделитель `border-t` над «Уже есть аккаунт?» | та же причина; блок «уже есть аккаунт» оформлен как низ листа |

`GuestSupportLink` используется ещё на `/reset-password`, `/recover` и
`/recover-subscription` — там капсула появляется автоматически (это ожидаемо и
проверено на `/recover`).

---

## 4. Критерии приёмки (проверять числами, не «на глаз»)

Страницы: `/sign-in`, `/register`, `/recover`. После каждой выкладки — hard reload
(в приложении есть service worker, он отдаёт старую оболочку и создаёт ложное
«не выложилось»).

1. **Чип провайдера.** Селектор `a[href^="/api/v1/auth/ext/"]`.
   В покое и под курсором `border-top-color` кольца **не меняется**; у вложенного
   `span` под курсором `getComputedStyle(span).scale` = `1.35`,
   `translate` = `0px -1px`. Под `:focus-visible` — то же плюс видимое кольцо фокуса.
2. **Капсула поддержки.** Элемент `a.support-glass`: `height` 40 px, ширина =
   ширина текста + 40 px (по 20 px `padding`), `closest('.entry-panel') !== null`.
   На `/register` над блоком «уже есть аккаунт» видна линия `border-top`.
3. **Ряд провайдеров внутри листа:** `document.querySelector('a[href^="/api/v1/auth/ext/"]')`
   → `closest('.entry-panel') !== null` на `/sign-in` и `/register`.
4. **Сборка на сервере — из этого кода:** `require('/app/package.json').version` = `0.9.7.65`
   и в `/app/web/assets` есть чанки с маркерами правки: `guest-support-link-*.js`
   содержит `support-glass`, `external-auth-buttons-*.js` — `group-hover:scale`, а строки
   `LifeBuoy` в JS нет вовсе. Имя `index-*.js` сверять с локальным **нельзя**: хеш зависит
   от build-args (`REIWA_VERSION`/`REIWA_GIT_SHA`), у локальной сборки и у образа он разный
   при одном и том же коде (291 845 байт у обоих).
5. Логи контейнера после рестарта: нет `ERROR` в первые минуты (панель/тарифы живы,
   `/api/v1/ready` отвечает 200).

Готовые значения из проверки этого среза: `scale: 1.35`, `translate: 0 -1px`,
капсула 268 px при тексте 227 px, `height: 40px`, родитель `.entry-panel`.

Как наводить: `:hover` не срабатывает от `dispatchEvent` — нужен настоящий ввод
(CDP `Input.dispatchMouseEvent`, Playwright `hover()`, Selenium `moveToElement`),
и только потом читать `getComputedStyle`.

Экранные состояния, которые стоит снять: вход в покое, вход с наведением на чип,
регистрация с прокруткой до низа листа, `/recover`.

---

## 5. Сборка

Веб требует **Node 26** (`web/package.json` → `engines.node: "^26.0.0"`, `.nvmrc` = 26)
и **npm**: lockfile — `package-lock.json`, `pnpm` для веба не годится.

```bash
cd web
npm ci
npm run build          # tsc -b && vite build → web/dist (в git не лежит, в .gitignore)
```

Отдельные проверки перед выкладкой:

```bash
cd web && npx tsc -b --noEmit && npm run lint
```

Полный образ (бэкенд + бот + SPA) собирается из корня:

```bash
docker build -t reiwa-local:e3c4977 .
```

Особенности сборки:
- проверено на этом срезе: `tsc -b` → 0, `vite build` → 0, на выходе
  `dist/assets/index-BfQNyFgR.js` (291 845 байт) и `dist/sw.js` (service worker,
  injectManifest). Сборка на Node 24.21 при `engines "^26"` даёт **тот же** бандл
  (имя хешируется по содержимому), то есть для самой сборки версия не критична —
  но образ и CI собираются на 26, не расходиться с ними;
- стадия `build-web` копирует `src/application/ports/public-config-persistence.port.ts`
  из бэкенда — Vite импортирует этот файл из веба; локально он уже на месте,
  в изолированной сборке его нужно положить по тому же пути;
- `web/src/index.css` использует `@supports (backdrop-filter…)`: без этого блока
  Lightning CSS выбрасывает `backdrop-filter` в Chromium. Не «оптимизировать»;
- `web/dist` руками не править: он не в git, изменения потеряются при следующей сборке.

---

## 6. Выкладка на сервер

Правильный путь (так и сделано на боевом сервере) — **свой образ** из этого коммита:

```bash
# из корня этого репозитория
docker build -t reiwa:fork-92871bf .
sed -i 's#image: ghcr.io/dizzzable/reiwa:[^ ]*#image: reiwa:fork-92871bf#' docker-compose.yml  # оба сервиса
docker compose up -d --force-recreate reiwa reiwa-bot
```

Откат: вернуть `image:` из `docker-compose.yml.bak-<timestamp>` (там пин на
`:sha-<upstream>`), `docker compose up -d --force-recreate` — образ upstream остаётся
на диске.

Чего делать НЕ надо (осталось в истории как временный обход): копировать собранный
веб в работающий контейнер —

```bash
docker cp web/dist/. reiwa:/app/web/ && docker restart reiwa
```

это живёт до первого `--force-recreate`, оставляет в `/app/web/assets` мусор от прошлых
сборок и не переживает обновление. Прежний вариант через оверлей (оставлен ниже для
случая, когда своих образов нет):

```bash
# на сервере, в каталоге с исходниками этого среза
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build --force-recreate reiwa reiwa-bot
```

Оверлей `docker-compose.build.yml` собирает образ из исходников, но тегирует его
как `ghcr.io/dizzzable/reiwa:latest`, то есть **перекрывает локальный тег upstream**;
последующий `docker compose pull` вернёт upstream. Кто хочет независимости — собрать
под своим тегом и указать его в `docker-compose.override.yml`
(`image: reiwa-local:<tag>`, `pull_policy: never`, Compose v2).

Проверка после выкладки:

```bash
docker exec reiwa sh -c 'ls /app/web/assets | grep "^index-"'
docker exec reiwa node -e "console.log(require('/app/package.json').version)"
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:${REIWA_PORT:-5000}/api/v1/ready
docker logs --tail 100 reiwa | grep -i error
```

---

## 7. Грабли (уже стоили времени)

1. **`latest` двигается только тегом `v*`.** Push в `main` публикует `:main` и
   `:sha-…`, но не `:latest`. Поэтому «автор выложил» и «pull дал новое» — разные
   утверждения: сверять `Docker-Content-Digest` тегов `:latest` / `:main` /
   `:sha-<commit>` по GHCR, а не верить ощущению.
2. **`docker cp` живёт до пересоздания контейнера** (см. §6).
3. **Service worker кэширует оболочку.** После выкладки открывать новую вкладку,
   иначе на экране старая сборка.
4. `git archive` на Windows отдаёт CRLF (+1 байт на строку) — сверять содержимое,
   а не размер файла.
5. `web/dist` в git нет; правки — только в `src`.
6. SPA отдаёт API из `/app/web`; отдельный nginx (`web/Dockerfile`) — вариант для
   другой схемы раздачи, в этой не используется.
7. Комментарии в вебе — подробные, «почему так», на английском. Сохранять стиль:
   по ним восстанавливается история решений, включая вкусовые.

---

## 8. Открытые пункты

1. **Постоянный образ** из этого среза (см. §6) — не сделано.
2. **PR в upstream**: все три куска — это 5 файлов из §3; их можно оформить одним
   PR, чтобы не расходиться с upstream при каждом обновлении.
3. **Размер вторичных кнопок** «Забыли пароль?» / «Создать аккаунт»: сейчас
   `size="md"`; в более ранней версии владельца было `sm`. Вкусовое — спросить
   владельца, не менять молча.
4. **Мобильный Safari / iOS** не проверялся (нет доступа к устройству).
5. `npm run lint` и e2e после правок не прогонялись; `tsc` проходит (он внутри
   `npm run build`).

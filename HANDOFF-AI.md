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
| `web/src/features/auth/entry-visual.tsx` | вторая панель на ПК («две панели»): планета/фото/клип/знак — новые в 0.9.7.66 |
| `web/src/lib/entry-settings.ts` | разбор `entry` из публичного конфига панели (состав, ширина, плотность, формат) |
| `web/src/features/auth/external-auth-buttons.tsx` | ряд OAuth-чипов + Telegram Login Widget |
| `web/src/features/auth/provider-icons.tsx` | брендовые иконки провайдеров (inline SVG) |
| `web/src/features/support/guest-support-link.tsx` | «написать в поддержку» для гостя |
| `web/src/index.css` | `.entry-panel`, `.support-glass`, `press-*`, водяные знаки, `prefers-reduced-motion` |

Каркас образа — корневой `Dockerfile` (стадии `deps` → `build` → `build-web` →
`prod-deps` → `runtime`); для отдельной раздачи статики есть `web/Dockerfile`
(nginx), в проде он не используется.

---

## 2. Состояние этого среза

- База: **upstream 0.9.7.66** (`fd540ed`, тег `v0.9.7.66`) — «Экран входа» из панели,
  планета на второй панели, цены EMR.
- Сверху **merge-коммит `444c209`** (ветка `sync/0.9.7.66`, слита в `main`): из
  четырёх кусков, которые форк держал с 0.9.7.65, автор перенял к себе два —
  «одну плитку» (провайдеры и выход внутри `.entry-panel`) и чипы без хардкода.
  Осталось наше (см. §3): капсула `.support-glass` без иконки, разделитель на
  регистрации, брендовые диски иконок + запасной ключ, allowlist провайдеров.
- Ветка `main`, запушена. Сборка из этого коммита — то, что сейчас работает на
  сервере владельца (бандл `web/dist/assets/index-DaHix3Ri.js`; имя бандла —
  единственный надёжный маркер, что на сервере именно эта сборка).
- На боевом сервере **свой образ** `reiwa:fork-444c209` из этого коммита: оба
  сервиса (`reiwa`, `reiwa-bot`) на нём, см. §6.
- Панель на сервере — **rezeis 0.9.7.84** (`ghcr.io/dizzzable/rezeis:sha-7474141`):
  без неё новые переключатели экрана входа не появятся (кабинет читает `entry` и
  `pricingDisplay` из публичного конфига), миграций в этом выпуске нет.
- Не сделано: PR в upstream (§8).

Дальше по тексту «этот репозиторий» = этот срез, «upstream» = `github.com/dizzzable/reiwa`.

---

## 3. Что изменено против upstream и почему

Upstream 0.9.7.65 перенёс к себе почти весь экран входа владельца (стеклянный лист,
`press-*`, водяные знаки, `.support-glass` в CSS, `ProviderIcon`). В 0.9.7.66 автор
пошёл дальше и **сам** сделал «одну плитку»: провайдеры и выход живут внутри
`.entry-panel`, `ExternalAuthButtons`/`GuestSupportLink` принимают `className`, экран
входа собирается из панели (`entry`: состав, заголовки, ширина, плотность, «две
панели» на ПК). Наш merge-коммит `444c209` оставляет поверх этого только то, что
владелец просил отдельно:

| Файл | Что наше | Зачем |
|---|---|---|
| `web/src/features/support/guest-support-link.tsx` | капсула `.support-glass` по ширине подписи, без иконки `LifeBuoy` и без «Нужна помощь?»; `className` кладётся на саму капсулу | «тихий выход» из формы, а не вторая брендовая кнопка; на экранах, где чат выключен, ссылка рендерит `null` и не оставляет пустой полосы |
| `web/src/features/auth/register-page.tsx` | волосяной разделитель `border-t` + `pt-4` над «Уже есть аккаунт?» | блок читается как низ листа, а не как подпись на фотографии оператора |
| `web/src/features/auth/external-auth-buttons.tsx` | ряд провайдеров = всё, что ответил сервер, кроме `TELEGRAM` (вместо `OAUTH_PROVIDERS = GOOGLE/YANDEX/MAILRU`); `flex-wrap`, чтобы пятый провайдер не вылезал за лист | allowlist молча скрывал новых провайдеров, включённых в панели |
| `web/src/features/auth/provider-icons.tsx` | Yandex / Mail.ru / Telegram — белый глиф на фирменном диске; неизвестный провайдер → `KeyRound`, а не пустая кнопка | ряд должен читаться как брендовые кнопки и не показывать пустой кружок |
| `web/src/index.css`, `web/src/hooks/use-press-tilt.ts` | только комментарии (убрано имя прежнего лендинга владельца) | вывод сборки не меняется |

Чипы входа (`ProviderChip`: кольцо в покое не меняется, под курсором/фокусом
всплывает и растёт иконка `group-hover:scale-[1.35]`) — с 0.9.7.66 это **upstream**,
в форке их больше нет.

`GuestSupportLink` используется ещё на `/reset-password`, `/recover` и
`/recover-subscription` — там капсула появляется автоматически (это ожидаемо и
проверено на `/recover`; на `/recover` она под листом, а не внутри него — там нет
`.entry-panel`).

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
4. **Сборка на сервере — из этого кода:** `require('/app/package.json').version` = `0.9.7.66`
   и в `/app/web/assets` есть чанки с маркерами правки: `guest-support-link-*.js`
   содержит `support-glass`, `group-hover:scale` встречается в чанке витрины/чипов, а строки
   `LifeBuoy` в JS нет вовсе. Имя `index-*.js` сверять с локальным **нельзя**: хеш зависит
   от build-args (`REIWA_VERSION`/`REIWA_GIT_SHA`), у локальной сборки и у образа он разный
   при одном и том же коде. На этом срезе бандл образа — `index-DaHix3Ri.js`,
   стили — `index-DcylyclJ.css`.
5. Логи контейнера после рестарта: нет `ERROR` в первые минуты (панель/тарифы живы,
   `/api/v1/ready` отвечает 200), в `reiwa-bot` — `panel capabilities … panelVersion 0.9.7.84`.

Готовые значения из проверки этого среза: `scale: 1.35`, `translate: 0 -1px`,
капсула 268 px при тексте 227 px, `height: 40px`, родитель `.entry-panel`;
на регистрации разделитель — `border-top 0.8px` и `padding-top 16px`.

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
docker build -t reiwa-local:444c209 .
```

Особенности сборки:
- **на этой Windows-машине npm нет** (в рантайме DSH лежит только `node.exe`), поэтому
  `web/` локально не собирается: перед выкладкой проверять типами/сборкой **на сервере
  в Docker** — стадия `build-web`/`build` в Dockerfile сама делает `npm ci && tsc -b &&
  vite build`, ошибка типов роняет сборку образа, лог — `/opt/reiwa/build/build-<sha>.log`;
- `web/src/index.css` использует `@supports (backdrop-filter…)`: без этого блока
  Lightning CSS выбрасывает `backdrop-filter` в Chromium. Не «оптимизировать»;
- `web/dist` руками не править: он не в git, изменения потеряются при следующей сборке;
- стадия `build-web` копирует `src/application/ports/public-config-persistence.port.ts`
  из бэкенда — Vite импортирует этот файл из веба.

---

## 6. Выкладка на сервер

Правильный путь (так и сделано на боевом сервере) — **свой образ** из нужного коммита.
Исходников на сервере нет как git-репозитория: скачивается zip нужного коммита и
распаковывается (на сервере **нет `unzip`**, только `python3`):

```bash
cd /opt/reiwa/build
curl -sL -o reiwa-444c209.zip https://codeload.github.com/Asteliat/reiwa/zip/444c209
rm -rf src-444c209 && mkdir -p src-444c209
python3 -m zipfile -e reiwa-444c209.zip src-444c209
cd src-444c209/reiwa-444c209
nohup docker build -t reiwa:fork-444c209 . > /opt/reiwa/build/build-444c209.log 2>&1 < /dev/null &
```

Сборка идёт 6–8 минут; `docker build` в фоне **обязательно** с `</dev/null >log 2>&1`,
иначе SSH-канал держится и `scan.py` отваливается по таймауту (90 с).

Дальше — переключение compose и пересоздание (обязательно `--force-recreate`,
`image:` меняется, но контейнер сам не перезапустится):

```bash
cd /opt/reiwa
cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d-%H%M%S)
cp .env .env.bak-$(date +%Y%m%d-%H%M%S)   # пересоздание перечитывает .env с диска
grep -nE '^[A-Za-z_][A-Za-z0-9_]*=[ ]*$' .env   # пустой ключ = сервис не поднимется
sed -i 's#image: reiwa:fork-<old>#image: reiwa:fork-444c209#g' docker-compose.yml
nohup docker compose up -d --force-recreate reiwa reiwa-bot > /tmp/reiwa-up.log 2>&1 < /dev/null &
```

Панель обновляется отдельно, в `/opt/rezeis` (пин на тег `sha-<short commit>`, полный
40-символьный хеш в реестре не существует):

```bash
docker pull ghcr.io/dizzzable/rezeis:sha-7474141
cd /opt/rezeis && cp docker-compose.yml docker-compose.yml.bak-$(date +%Y%m%d) \
  && sed -i 's#ghcr.io/dizzzable/rezeis:sha-<old>#ghcr.io/dizzzable/rezeis:sha-7474141#g' docker-compose.yml \
  && docker compose up -d
```

Откат: вернуть `image:` из `docker-compose.yml.bak-<timestamp>` (там пин на
`:sha-<upstream>` или прежний форковый тег), `docker compose up -d --force-recreate` —
прежний образ остаётся на диске. Откат панели — так же по её бэкапу.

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
8. **`scan.py` рвётся на 90 с** (`exec_command(timeout=90)`): долгие команды
   (`docker compose up`, `docker build`) запускать в фоне с `nohup … </dev/null >log 2>&1 &`,
   а результат читать отдельной короткой командой.
9. **На сервере нет `unzip`** — распаковка `python3 -m zipfile -e <zip> <dir>`.
10. **Кавычки через PowerShell → ssh → bash** — главный источник мусорных ошибок:
    вложенные `"` и `$(...)` съедаются. Внутренние кавычки — одинарные, команды
    без подстановок; для проверок, где нужен JSON, — `cat` файла через `scan.py`
    и разбор локально.
11. **Панель живёт в `/opt/rezeis`**, а не в `/opt/reiwa`: в `/opt/reiwa/docker-compose.yml`
    только `reiwa`, `reiwa-bot`, `reiwa-redis` (+ `telegram-bot-api`).
12. **`--force-recreate` перечитывает `.env` с диска, а не берёт env из старых
    контейнеров.** 2026-12-05 16:54 в `/opt/reiwa/.env` оказались пустыми
    `BOT_TOKEN` и `BOT_SUPPORT_USERNAME` (кто перезаписал файл — не установлено:
    mtime 16:54, ключи остались, значения стёрлись). Старые контейнеры работали
    с прежним env, а после `--force-recreate` упали оба: API — `Invalid Reiwa
    environment configuration: BOT_TOKEN`, бот — `startup failed: BOT_TOKEN is
    required in production`. Токен восстановлен из
    `.env.before-rezeis-token-20261005-163028`, проверен `getMe` (200) и вписан
    обратно; бэкап файла — `.env.bak-20261205-165713`. Перед пересозданием:
    `cp .env .env.bak-$(date +%Y%m%d-%H%M%S)` и
    `grep -nE '^[A-Za-z_][A-Za-z0-9_]*=[ ]*$' .env`.

---

## 8. Открытые пункты

1. **PR в upstream**: осталось четыре файла из §3 (капсула, разделитель, allowlist,
   диски иконок) — этого достаточно, чтобы не расходиться с upstream на каждом
   релизе. «Одну плитку» и чипы автор уже сделал сам.
2. **Размер вторичных кнопок** «Забыли пароль?» / «Создать аккаунт»: сейчас
   `size="md"`; в более ранней версии владельца было `sm`. Вкусовое — спросить
   владельца, не менять молча.
3. **Мобильный Safari / iOS** не проверялся (нет доступа к устройству).
4. `npm run lint` и e2e после правок не прогонялись: на машине нет npm, проверка —
   только типами и сборкой внутри `docker build` на сервере.
5. **Новые настройки экрана входа** (0.9.7.84 + 0.9.7.66) ещё не включались: экран
   работает на дефолтах (классический вид, стекло, провайдеры и поддержка включены).
   Если владелец включит «две панели»/планету — проверить, что наша капсула и
   разделитель не конфликтуют с новой витриной (`.entry-panel` остаётся тем же).

# Где мы остановились

Короткая сводка для основателя и для любого агента, который продолжает работу.
Обновляется в конце каждой рабочей сессии. Подробности — `backlog.md`, история — `CHANGELOG.md`.

**Последнее обновление:** 2026-11-30 (вечер)

## Состояние одной строкой
Продукт — **BeContact**, сайт **https://becontact.app**. Доработки перед ревью Apple выкачены, политика опубликована, **анкета App Privacy опубликована**, **сборка 0.3.0 (build 3) собрана и отправлена в TestFlight**. Дальше — проверить 0.3.0 на iPhone и страница App Store.

## С чего начать в следующий раз
1. **Проверить 0.3.0 из TestFlight** на iPhone: имя «BeContact» под иконкой, новая иконка, вход, AI-согласие. OTA теперь идут только на runtime 0.3.0 (`--platform ios`).
2. По желанию — заставка (splash) со знаком в следующей сборке.
3. **Страница App Store (SC-071)**: подзаголовок, описание, ключевые слова, скриншоты, категория (Бизнес / Продуктивность).
4. **Оплата Pro через IAP (SC-060) — до 4 января 2027.**
5. Юристу — 20 вопросов из `docs/06-business/legal/README.md` до публичного запуска.

## Сделано 2026-11-30
- **App Privacy** в App Store Connect заполнена и опубликована по `docs/06-business/legal/app-privacy-labels.md`: 11 типов данных, все App Functionality, Linked, без Tracking.
- PR #21: версия 0.3.0, из `assets/icon.png` убран альфа-канал (Apple не принимает прозрачную иконку). Сборка 0.3.0 build 3 (EAS, проект `@hooovos-team/smart-contacts`), авто-отправка в App Store Connect.
- Сборку запускать **только из `apps/mobile`** (`cd .../apps/mobile && npm_config_cache=... npx eas-cli build ...`). Из корня EAS создаёт новый проект — так случайно появился пустой `@hooovo/smart-contacts` в личном аккаунте (удалить на expo.dev, не срочно).
- Локально пропадал `apps/mobile/node_modules` — восстановить `npm ci` в `apps/mobile`.

## Сделано 2026-11-24
- PR #18: белая Wallet-карта с логотипом BeContact (`docs/02-design/wallet-white.png`), иконка приложения (`apps/mobile/assets/icon.png`, появится в 0.3.0).
- PR #19: SC-070 — политика и условия опубликованы на becontact.app, ссылки в приложении и в окне согласия на AI (OTA).
- PR #15: SC-100 (согласие на AI), SC-101 (пожаловаться / заблокировать), SC-104 (удаление контактов). Миграции 0013, 0014 применены; OTA; AI-функции задеплоены (ai-assistant v5, classify-contacts v6, daily-picks v2) — без согласия сервер отвечает 403.
- PR #16: при запуске без связи — экран «Нет связи — Повторить» вместо регистрации (у основателя открывалась регистрация, когда телефон был без интернета).
- **Новая ежедневная обязанность основателя:** раз в день проверить жалобы — Supabase → SQL Editor: `select * from profile_reports where status = 'new' order by created_at;` (инструкция в `docs/01-product/features/profile.md`).
- Переименование в BeContact, домен becontact.app (GoDaddy → Vercel), PR #12, OTA.
- PR #14: SC-102, SC-103, SC-105. Миграции 0010, 0011, 0012 применены в базе (в этом порядке; 0012 — после OTA и проверки на iPhone).
- Телефон в `profiles` напрямую не читается: приложение — `profile_phone(id)` (свой всегда, чужие до 50 в день), сайт — сервером с `SUPABASE_SECRET_KEY` (Vercel, Production), vCard 20/час на IP. Откат 0012: `grant select on public.profiles to anon, authenticated;`.
- Подтверждение почты не включаем (решение основателя).

## Открытые ветки и PR
- PR #11–#16 влиты в `main` (2026-11-24). Открыта только старая ветка `feat/SC-070-privacy-terms`.
- **Ветка `feat/SC-070-privacy-terms`** (PR ещё не открыт, НЕ публиковать до пунктов 1–6): тексты `docs/06-business/legal/` (RU/EN), страницы `/privacy` `/terms` (`apps/web/api/legal.js`, генератор `scripts/build-legal.mjs` → `_legal-content.js`), ссылки в приложении (вход, профиль), ответы для App Privacy, 20 вопросов юристу в `docs/06-business/legal/README.md`.

## Решено 2026-11-18
- Оператор в документах — физлицо Hovhannes Ghazaryan, Ереван (без домашнего адреса), контакт hooovo.g@gmail.com, право РА, 18+.
- Домен пока не покупаем: `smart-contacts.vercel.app/privacy` для Apple подходит; после выбора названия — домен + редирект со старого адреса.
- App Privacy: цель данных только App Functionality, трекинга нет. Армянская версия текстов — к публичному запуску.

## Для юриста (до публичного запуска, не блокирует TestFlight)
Контакты третьих лиц (ст. 18(4) закона РА — уведомление?), статус физлица как оператора и приём платежей, передача данных в ЕС/США (ст. 27), здоровье в заметках (спецкатегория). Полный список — `docs/06-business/legal/README.md`. Идея «Вас ищут» (`needs-matching.md`) — тоже только после юриста.

## Что сделано 2026-11-16 (ночь) — версия 0.2.0
- Раскладка контактов с AI починена (Sonnet 5.5 отклонял forced tool_choice → structured outputs).
- Миграция 0009 (фото, «Сейчас ищу», дни рождения, «Стоит написать», приглашения) — применена, security-review пройден.
- Функции `daily-picks` и обновлённый `ai-assistant` задеплоены.
- Приложение 0.2.0 (build 2) собрано и отправлено в TestFlight: профиль на месте, «Сегодня», AI-интро, приглашения, «Готово» на клавиатуре.
- PR #10 влит в main; сайт: страница приглашения `/i/<код>` работает.
- Спека «Вас ищут» (`features/needs-matching.md`, SC-090…096) — до разработки нужна проверка юристом.

## Что сделано 2026-11-16 (вечер)
- Вход через Apple проверен в TestFlight — работает. Обновления по воздуху работают (канал `production`).
- Телефон с выбором страны; ошибка «адрес занят» под полем адреса.
- «Мой профиль» = вид для других + шкала заполненности и быстрые кнопки «+».
- Pro всем на 2 месяца (миграция 0008), тариф больше нельзя поменять из приложения. Лимит AI — 10 сообщений в день.

## Что сделано 2026-11-12
1. **Порядок в разработке:** CI на GitHub (typecheck · lint · format · tests), ESLint/Prettier, проверки перед коммитом, защита `main`, 53 юнит-теста.
2. **База (Supabase):** индексы и RLS по советам advisors (63 замечания закрыты) — миграция 0005.
3. **Лимиты AI:** Free — 5 задач/мес, всем — лимиты в минуту/день; функции ai-assistant v2, classify-contacts v4 — миграция 0006.
4. **Отчёты о сбоях:** таблица `client_errors`, экран «Что-то пошло не так» — миграция 0007.
5. **Нагрузочный тест:** `tests/load/` (k6), ещё не запускался.
6. **Wallet-карта (SC-050):** по дизайну «Smart Contacts — Wallet-карта», сертификат Apple настроен (до 12.2027), проверена на iPhone.
7. **Исправлено:** QR вёл на закрытый адрес Vercel → теперь `smart-contacts.vercel.app`.
8. **Аудит backlog:** статус каждой задачи сверен с кодом.

## Ждёт основателя
- [x] Supabase → Apple провайдер включён (2026-11-16).
- [ ] Сборка есть — можно создать ключ **Sign in with Apple** (.p8) → секреты Supabase (в чек-листе `release-process.md`).
- [x] Название выбрано: **BeContact** (2026-11-24).
- [x] «BeContact» вписан и сохранён в App Store Connect (2026-11-24).
- [x] Домен **becontact.app** куплен (GoDaddy, 2026-11-24) и добавлен в Vercel-проект `smart-contacts` (www → 308 на корень).
- [x] DNS в GoDaddy настроен (2026-11-24): https://becontact.app открывает сайт, HTTPS работает, www → корень. Старый `smart-contacts.vercel.app` тоже работает — не выключать (старые QR и Wallet-карты).
- [x] Ссылки и тексты переведены на becontact.app / BeContact (2026-11-24): QR, профили, приглашения, Wallet-карта, сайт. Сканер принимает и старые QR `smart-contacts.vercel.app`. На телефоне — после OTA/сборки, на сайте — после влития PR.
- [ ] Дизайнеру: белая версия надписи для тёмного фона и знак в один цвет.
- [ ] Решить: вход по телефону (SMS платные) — нужен ли; срок блокировки handle удалённых аккаунтов (SC-073).
- [ ] Supabase → Authentication → включить **Leaked Password Protection** (последнее замечание безопасности).
- [ ] Сохранить копию папки `wallet-secrets/` (секретный ключ Apple) в менеджер паролей. В git её нет и быть не должно.
- [ ] Отдать юристу `docs/06-business/legal/README.md` (20 вопросов).

## Дальше по дороге к App Store (после пунктов 1–6)
1. Название BeContact выбрано → домен → сайт/Wallet/приглашения под новым именем → страница App Store (SC-071).
2. Оплата Pro через Apple IAP (SC-060) — **до 4 января 2027**, когда у первых пользователей кончается бесплатный Pro.
3. Ключ Sign in with Apple (.p8) в секреты Supabase (отзыв токенов при удалении аккаунта).
4. Мелочи: SC-073 (handle удалённых), SC-083 (фото на Wallet-карте), SC-053, SC-018.

## Как продолжить работу
- Запуск приложения на iPhone: `npm_config_prefix="$HOME/.npm-global" npx expo start --tunnel` в `apps/mobile`, QR из терминала → Expo Go (аккаунт Expo: hooovo). Через Wi-Fi телефон до Mac не достаёт — нужен туннель.
- Перед любым коммитом: `npm run check` (то же, что CI).
- Симулятора iPhone нет: на Mac не установлен Xcode.
- Сборка в TestFlight: в `apps/mobile` → `npx eas-cli build --platform ios --profile production --auto-submit` (сертификаты и API-ключ App Store Connect хранятся в EAS).
- Вход через Apple, камера, фото, Wallet, SMS проверяем только в сборке TestFlight, не в Expo Go.
- Новые нативные модули → новая EAS-сборка и поднять `version` в `app.json` (runtimeVersion = appVersion), иначе OTA уронит старые сборки. Только JS → `eas update --branch production --environment production`.
- Серверные функции деплоятся через Supabase MCP (`deploy_edge_function`, с файлами `../_shared/*`); CLI Supabase не залогинен.

## Адреса
- Публичный сайт / профили: **https://becontact.app** (домен в GoDaddy, DNS → Vercel). Старый https://smart-contacts.vercel.app работает и не выключается — на нём старые QR и Wallet-карты. Адрес `*-how-iq.vercel.app` закрыт защитой Vercel — не использовать.
- Supabase: проект `nqaooorpdptdsucgmwkg`. Vercel: проект `smart-contacts` (команда HowIQ).
- Дизайн Wallet-карты: холст «Smart Contacts — Wallet-карта» в claude.ai.

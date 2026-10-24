# Vercel CLI #17528: петля EPIPE в handleUnexpected съела эфемерные порты macOS

- Апстрим: https://github.com/vercel/vercel/issues/17528 (open, без меток), фикс-PR https://github.com/vercel/vercel/pull/17561 (open).
- Статус: `COMMENT-FIRST` — новый issue не заводим, корень тот же; добавляем комментарий с сетевой стороной, которой в треде нет.
- Комментарий: опубликован 23.10 после «да» founder'а — https://github.com/vercel/vercel/issues/17528#issuecomment-6377307376. Дальше `WATCH`: ждём влития #17561.

## Инцидент 23.10.2026 ~20:40 (Буэнос-Айрес)

`node /opt/homebrew/bin/vercel logs --help` (CLI 54.0.0, Node 24.1.0, macOS 15.7.1 / Darwin 24.6.0), жил ~5–6 мин, родитель неизвестен. Держал 15 683 сокета в CLOSE_WAIT: 13 788 к 64.239.109.65:443 и 1 895 к 64.239.123.1:443 (сети VERCEL-10/11; 64.239.123.1 — `telemetry.vercel.com`). Эфемерные порты 49152–65535 кончились, исходящие соединения на машине падали с `connect: can't assign requested address`. После смерти процесса CLOSE_WAIT → 0, сеть вернулась.

## Repro (23.10, на этой машине, с лимитом времени)

Runner-контейнер не нужен: баг macOS-клиента, повтор безопасен с kill по таймеру. Скрипт — `/tmp/vc-repro/mon.sh` (временный).

| Вариант | 54.0.0 | 65.2.0 (нативный бинарь) |
|---|---|---|
| `vercel logs --help` в файл | выход за ~1 с, 0 TCP | — |
| `vercel logs --help 2>&1 \| true` | петля, CPU ~115%, RSS 0.3→1.2 ГБ, abort через ~60 с; 0 TCP | петля, CPU 110%, RSS 722 МБ за 6 с |
| stderr закрыт на середине справки (`2> >(head -c 200)`) | чистый выход | — |
| fd 0–2 закрыты (`>&- 2>&-`) | чистый выход | — |
| `| true` без `CLAUDECODE` | петля | — |

Сэмпл стека: `TriggerUncaughtException` → `PrepareStackTraceCallback` — та же петля, что в #17528.

Сокеты в повторе не воспроизвелись: в моих вариантах EPIPE случается до создания `client`, `reportError` → `getScope(undefined)` падает без сети. Гипотеза по коду 54.0.0 (`dist/index.js` `handleUnexpected` → `reportError` → `getScope` → `getUser` + `getTeamById`): если поток рвётся после создания авторизованного `client`, каждый виток петли шлёт запросы к API и не закрывает сокеты. Не подтверждено.

Деталь для агентов: при `CLAUDECODE=1` CLI на старте пишет в stderr `<claude-code-hint …>`, так что агентский запуск с уже закрытым пайпом падает на первой же записи.

## Merge history

Не PR-кандидат: фикс уже в #17561, свой PR не готовим.

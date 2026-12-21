---
name: skill-seo-spider-agent-batch-processing-txt
description: Use when running serial SEO TXT page analyses.
version: 0.1.0
author: Spara Daniil, Hermes Agent
license: MIT
platforms: [macos]
metadata:
  hermes:
    tags: [sharespider, seo-txt, batch, content-brief, serp]
    related_skills: [semantic-core-research, skill-clustering-soft-star]
---

# SEO Spider Agent — Serial SEO TXT Batch

Запускай полный SEO TXT-анализ для набора отдельных URL в нативном ShareSpider/SEO Spider Agent. Каждая URL — самостоятельная карточка: собственная страница, основной ключ, дополнительные ключи и ровно её top-10 конкурентов.

## When to Use

- Нужен пакетный полный SEO TXT-анализ нескольких посадочных страниц.
- Для каждой страницы уже есть основной ключ и конкурентный corpus из organic top-10.
- Не использовать для одного общего анализа всего сайта или если SERP ещё не собраны.

## Prerequisites

- Приложение установлено и запущено на macOS.
- Для каждой карточки заданы: `ownURL`, `mainQuery`, `additionalQueries`, 1–10 `competitorURLs`, язык, регион, минимум пересечений n-грамм.
- Конкурентные URL — финальные адреса после редиректов, не Google redirect URL.

## Procedure

1. Создай матрицу страниц. Не смешивай top-10 разных mainQuery: каждому `ownURL` передай только его собственный corpus.
2. Передай задачу в локальный file bridge как `pending-seo-text-task.json` с `runEverything: true`, а команду `sharespider://seo-text?start=1` — через `pending-command.txt`.
3. Запускай строго последовательно: bridge хранит один pending payload; следующую карточку ставь только после `state: completed` или `state: error` предыдущей.
4. Для каждой задачи проверь `seo-text-task-status.json`: сохрани `itemID`, статус и строку вида `N/M pages parsed`.
5. После всей очереди прочитай `seo-text-analyses.json`; по itemID подтверди существование карточки, main query, список документов и фактическое число успешно разобранных страниц.
6. Если нужны только производные AI-артефакты для уже созданных карточек, не запускай full pipeline: сначала поставь UUID-only batch `Google NLP / Semantic Triples`, дождись per-ID success, затем UUID-only batch `Ai мнение`. Оба действия используют только сохранённые documents и не выполняют URL fetch/rebuild.
7. Сформируй сводку: URL, main key, дополнительные ключи, 10 конкурентов, itemID, parsed coverage, статусы NLP и Ai мнение, предупреждения/ошибки. Все карточки остаются сохранёнными в приложении.

## Full Pipeline

`runEverything: true` обязан выполнить: пересбор страниц → Google NLP entities/triples → нормализацию/рекомендации → AI heading review → Content Brief. Недоступность зависимого API является warning соответствующего этапа, но не отменяет успешный page rebuild.

## Pitfalls

- Не клади две задачи в bridge одновременно: последняя перезапишет первую.
- Не заявляй «top-10 обработан» по одному только списку URL: сообщай реальное `N/M pages parsed`.
- Не интерпретируй parser failure как отсутствие конкурента или отрицательный SEO-сигнал.
- Если MCP-схема не передаёт `runEverything`, используй payload file bridge напрямую и проверь поле в записанном JSON.
- Не запускай Ai мнение до завершения Google NLP/Triples, если мнение должно учитывать entities и triples.

## Verification

- На каждую входную URL есть одна подтверждённая карточка по её itemID.
- В каждой карточке сохранены её mainQuery, ownURL и не более 10 релевантных competitorURLs.
- Каждая очередь дождалась terminal status до отправки следующей.
- Итог указывает parsed coverage для каждой карточки и не скрывает недоступные страницы.
- Для UUID-only обновления подтверждены per-ID Google NLP/Triples и Ai мнение; rebuild не запускался.

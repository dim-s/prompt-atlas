# LESSONS — prompt-atlas

рождён 2026-08-29 · вход: 2 сигнала (сессия v1.7.0, вердикт dmitry-manager) → 1 урок (candidate) + 1 наблюдение в карантине; к 2026-09-24 — 2 урока из 10 сигналов

## active

| id | адресат | триггеры | мишень (кратко) |
|----|---------|----------|------------------|
| [L-0001-rename-residual-token](L-0001-rename-residual-token.md) | executor | rename, model-version, new-model, cross-vendor-claim, residual-token, stale-claim, sampling, grep, follow-up, every-other-current, first-documented, only-model, quantifier-claim | утверждение о множестве моделей (ставшее ложным или своё «first/only/every») не сверено grep-ом с репо |
| [L-0002-status-claim-wider-than-done](L-0002-status-claim-wider-than-done.md) | executor | changelog, briefing, findings, status-doc, verified-claim, second-source, done-claim, nothing-new, negative-claim, source-tag, first-source, source-notes, each-file, not-subject, skip-list, snapshot-window, timestamp | статус-утверждение (в т.ч. «нового нет», «Не предмет» без прочитанной карточки, тег [1ст], «см. Source notes каждого файла») общей фразой шире сделанного |
| [L-0003-param-fact-from-lossy-read](L-0003-param-fact-from-lossy-read.md) | executor | webfetch, paraphrase, raw-source, scout-draft, subagent-report, verbatim-quote, documented-vs-inferred, grep-quote, curl-md, hf-raw, merged-cells, api-table, effort-field, thinking-toggle, negative-claim, param-mapping, capability-badge, strip-markup, negative-claim-field | факт или «дословная» цитата первоисточника взяты из промежуточного слоя (пересказ WebFetch, черновик разведчика, очищенная разметка), не сверены со строкой raw |

## candidate

| id | адресат | триггеры | мишень (кратко) |
|----|---------|----------|------------------|
| [L-0004-check-cannot-go-red](L-0004-check-cannot-go-red.md) | executor | plan, verification-step, fact-check, sample, check-input, red-criterion, grep-triage, gate-plan | проверка в плане не может покраснеть: вход из проверяемого продукта или нет критерия провала и срока |

---

[QUARANTINE.md](QUARANTINE.md) · [RETIRED.md](RETIRED.md)

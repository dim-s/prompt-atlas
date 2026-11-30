# LESSONS — prompt-atlas

рождён 2026-08-29 · вход: 2 сигнала (сессия v1.7.0, вердикт dmitry-manager) → 1 урок (candidate) + 1 наблюдение в карантине; к 2026-09-24 — 2 урока из 10 сигналов

## active

| id | адресат | триггеры | мишень (кратко) |
|----|---------|----------|------------------|
| [L-0001-rename-residual-token](L-0001-rename-residual-token.md) | executor | rename, model-version, new-model, cross-vendor-claim, residual-token, stale-claim, sampling, grep, follow-up, every-other-current, first-documented, only-model, quantifier-claim | утверждение о множестве моделей (ставшее ложным или своё «first/only/every») не сверено grep-ом с репо |
| [L-0002-status-claim-wider-than-done](L-0002-status-claim-wider-than-done.md) | executor | changelog, briefing, findings, status-doc, verified-claim, second-source, done-claim, nothing-new, negative-claim, source-tag, first-source, source-notes, each-file, not-subject, skip-list | статус-утверждение (в т.ч. «нового нет», «Не предмет» без прочитанной карточки, тег [1ст], «см. Source notes каждого файла») общей фразой шире сделанного |

## candidate

| id | адресат | триггеры | мишень (кратко) |
|----|---------|----------|------------------|
| [L-0003-param-fact-from-lossy-read](L-0003-param-fact-from-lossy-read.md) | executor | webfetch, paraphrase, raw-source, curl-md, hf-raw, merged-cells, api-table, effort-field, thinking-toggle, reasoning-knob, negative-claim, param-mapping, capability-badge, model-card, strip-markup | факт о параметре или возможности модели (бейдж supported) взят из пересказа WebFetch / плоской таблицы / очищенной от тегов разметки, не сверен с сырой разметкой |

---

[QUARANTINE.md](QUARANTINE.md) · [RETIRED.md](RETIRED.md)

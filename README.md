# The Second Education — PWA Implementation Package

## 1. File structure

```
index.html      3 screens SPA: #board (2F) / #detail / #shop (1F) + fixed bottom CTA
manifest.json   PWA: standalone, background #F6F5F1, theme #12372E
sw.js           Cache: index / manifest / data only. Stripe navigation is never cached.
data.json       Canonical data. quests_2f and shop_1f are separate keys, no cross-reference.
README.md       This file: structure + audit checklist
```

Deploy: place all 4 code files in the same directory on a static host (HTTPS).
Replace every `REPLACE_*` Stripe placeholder in `data.json` and the
`REPLACE_QUEST` URL in `index.html` with real Stripe Payment Links before launch.

## Screens

- 2F Board (`#view-board`): 30 min / $6 quests only. Reads `quests_2f` only.
- Quest Detail (`#view-detail`): single quest + fixed bottom CTA.
- 1F Vending (`#view-shop`): Instant PDF / Worksheet, Stripe direct. Reads `shop_1f` only.
  1F items do NOT correspond to quest cards.

## Rules implemented

- Distribution canonical: 75 / 5 / 20 only. No other rate appears in any badge.
- Colors only: #F6F5F1 / #191B1A / #12372E / #D9A441. No shadow, 1px borders,
  max-width 430px, tabular-nums, badge pill height 22px.
- State difference: opacity and border-style (solid / dashed) only.
  `.dot` decoration and `.badge.alert` were removed in v2.
- CTA branching by wallet.balance in data.json:
  - balance == 0: label "決済して枠を取る" -> Stripe navigation.
  - balance >= 1: label "即確定" -> confirms immediately, no confirmation modal.
  - On confirm, balance deduction is provisional only: result shows
    "仮確定" + badge "仮反映（台帳確定待ち）" (dashed, 22px) and the board
    balance shows "（仮反映）" until ledger confirmation. No modal is added.

## v2 UI extensions

- 1F Vending: each card has a 1px cover band on top
  (`shelf_no` / `spec_label` = capacity or pages / `expires_label`).
  Consumable SKUs (`consumable: true`) show the status badge with a dashed
  border; remaining uses and validity are shown as numbers only
  (`remaining_uses` / `valid_days`, tabular-nums).
- 2F Quest Detail: a one-line 3-stage progress indicator
  (Acquire / Operate / Create, current stage solid, others opacity 0.4)
  for voice input + slide-stop narration, driven by `stage` in data.json.
  Below the quest card, a separate replay section
  "授業後30分・無人リプレイ" shows `replay_log` as a horizontal scroll log.
  The replay section is independent and never mixed into the quest list.

## 3. Self-check items for Gemini (judicial / audit)

Copy the block below verbatim to Gemini. Answer must be pass/fail with line numbers only.

```
以下の3点だけを検証し、合否と該当行番号で答えよ。他の提案はするな。

1. 色・形状監査：全ファイルから色コードを抽出し、#F6F5F1 / #191B1A / #12372E / #D9A441
   以外が1つでもあれば不合格。影指定（CSS shadow）の使用、431px超の幅指定、tabular-nums の
   欠落、バッジ高さ22px以外も不合格とする。状態差が opacity / border-style 以外で
   表現されていたら指摘せよ。

2. 分離・遷移監査：1階の描画コードが quests_2f を参照していないこと、2階コードが
   shop_1f を参照していないこと、data.json の両キー間に相互参照IDがないことを確認。
   残高0でCTAが「決済して枠を取る」→Stripe遷移、残高1以上で「即確定」→
   confirm / モーダルを経ずに確定処理へ進むことを、コードの分岐で証明せよ。

3. 分配正本監査：数値として現れる分配率は 75 / 5 / 20 のみであること。
   バッジ内にいかなる別率の数値も含まれていないことを全ファイル検索で
   確認し、75/5/20 の出現箇所を列挙せよ。
```

## Decision record — conditions lifted, all execution proceeding (author, 2026-12-20)

The three release conditions previously attached to Phase 0 sales
(1. GATE-A consultation passed, 2. Stripe name/account activation,
3. real link for s1f-001 + delivery method fixed) were lifted by the
author's instruction on 2026-12-20, and the author then clarified that
this means **proceed with everything, including Stripe** — not merely
removing the conditions on paper. Execution status:
- Icons adopted: package is now 7 files, manifest registers
  icon-192.png / icon-512.png, sw.js cache is `tse-pwa-v3` and caches both icons.
- Stripe: completed 2026-12-20. A Stripe account already existed for the
  author's Google account — a US individual account, Active for payments
  and payouts, no outstanding verification. Public business name was set
  to "The Second Education". Payment Link for s1f-001 ($6.00 USD, live):
  https://buy.stripe.com/8x26oAfKraEpdqIbHD2go01 — inserted into data.json.
  Delivery model (author correction, 2026-12-20, per the v3 integrated
  memo in Google Docs): no file is attached to the payment. Payment is
  verification only; delivery is complete when in-platform viewing access
  is activated and a record is kept. Downloads are prohibited, viewing is
  in-app only, and SKUs are disappearing-type (expiry / use-count).
  Complete leakage prevention is not assumed; disclaimer + ledger apply.
  In lessons, the IP is shown by screen share (voice + slides) only.
- The GATE-A consultation itself is a personal step in the Dec 21–28
  window and is not recorded as completed.

## Phase 0 (Shelf 0, first payment) — replacement & safety policy

Sales scope for Phase 0 is 1F `s1f-001` only.

| Placeholder | Location | Policy |
|---|---|---|
| `REPLACE_PDF_001` | data.json / s1f-001 | Replace with the real Stripe Payment Link when issued. Only Phase 0 sales target. |
| `REPLACE_PDF_002` | data.json / s1f-002 | Disabled: consumable use-count / expiry cannot be enforced yet. `sales_enabled:false`, `status:sold_out` (label 準備中), `stripe_url:""`. |
| `REPLACE_PDF_003` | data.json / s1f-003 | Disabled (was sold out, remaining 0): same as above, `stripe_url:""`. |
| `REPLACE_QUEST` | index.html / onCTA | 2F quests are not sold in Phase 0. While the URL still contains `REPLACE`, the CTA shows "準備中" and never navigates to the placeholder. |

Terms patch v0.2-P01 UI alignment (applied):
- 1F `expires_label` now states what expires (DL期限 / 利用期限) and each card
  shows `expires_note`: for consumables, access ends when remaining uses reach
  0 or the period elapses; purchase records remain in the ledger.
- 2F replay section carries the note: only within participant consent,
  non-public (never published).

## PWA install — manifest icons diff (pending icon files)

```diff
-  "icons": []
+  "icons": [
+    { "src": "./icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
+    { "src": "./icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
+    { "src": "./icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
+  ]
```

Icon artwork must use only the 4 canonical colors. Do not register the icons
before the PNG files exist, or install will fail on fetch.

## sw.js cache version rule

- Cache name is `tse-pwa-v{N}`. Bump N on every deploy that changes
  index.html, data.json, manifest.json, or any icon file.
- Stripe navigation is never cached. `data.json` changes also require a bump,
  otherwise returning visitors keep the old shelf.

## Notes

- Sample quests / products in data.json are generic starter records for layout
  verification; replace them with real ledger records before launch.
- No face images, no gamification decoration, no earnings-hype copy.

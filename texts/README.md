# Goodo texts

The Goodo wording for VELO instances: the `texts` slot package (velo `tz-i18n.md` section 7.4;
data only, no code). Two parts, one package, because an instance has ONE `texts` package:

```
primer-package.yaml   schema: 1, contract: "1.0"
ui/ru.json            the UI overrides: only the strings that differ from velo's base catalogs
ui/uk.json            same for uk
ui/en.json            same for en
comms/ru.yaml         the message templates (comms 4.4), ru
comms/uk.yaml         same for uk
comms/en.yaml         same for en
README.md
```

Languages: `ru`, `uk`, `en` -- every language the product has. comms refuses to start when a language the
instance has on lacks a template, so a language is never left out.

## `ui/`: "session" instead of "practice"

Taken as they are from `goodo-texts` v0.1.2 (the repository `VELO2026-app/goodo-texts`, which this package
replaces for the instance). Owner decision: in Goodo the word "practice" is "session" everywhere in the UI,
for participants and masters, in all three languages (ru "практика" -> "сессия", uk "практика" -> "сесія",
en "practice" -> "session"). The rules, the exceptions and the way to update when velo adds keys are in
`goodo-texts/texts/README.md` (v0.1.2); check with `node frontend/scripts/validate-texts.mjs <this dir>` from a
velo checkout: it must print 0 problems.

### `ui/`: "group" instead of "school" (FE-321)

Owner decision of 3.12: in Goodo the word "school" is "group" everywhere a person reads it, in all three
languages (ru "школа" -> "группа", uk "школа" -> "група", en "school" -> "group"): the profile and the master's
list "My groups", the screens of the group (page, members, analytics, calendar, invitation, transfer), the
errors and confirmations, the notification categories, the admin screens, the web console and the message
templates of `comms/`. The grammar is one-to-one: both words are feminine and decline the same way, so only the
stem changes (ru школ- -> групп-, uk школ-/шкіл- -> груп-, en school -> group); the plural forms and the placeholders
are the base's. One uk exception: the preposition follows the sound, so "зі школи" is "з групи"
(`user.screens.schoolStudentProfile.unavailableHint` and the notice of `comms/uk.yaml` that says it, in its three channels). The overlay
is the base string with that one word changed and the "session" rules kept (`сесія`, `сессия`).

What stays "school" on purpose: the keys (`school.*`, `school_name`, `schoolPage`...: data, not words),
the names people gave their groups, the strings the backend sends itself, and the developer note `common._comment`
of the catalogs (not shown to people). Gold (`velo-brand`) is not touched.

### `ui/`: "student groups" (FE-322)

Owner decision of 3.12 (option A): once the school is "group", the master's group of students needs its own label where
the two meet. The students' groups are "Группы учеников" (uk "Групи учнів", en "Student groups"); the school stays
"группа" / "група" / "group". It is set in nine strings per language (the master's list and its menu row, the heading of
the group matches in its search, the audience option and its two messages, the "not in the group" line of the
check-in, and the two block warnings that say "в список «Удалённые»" instead of "в группу «Удалённые»"). Not touched:
`errors.not_in_audience` and `user.screens.checkin.restrict.groupOnly` (one backend code covers a refused students'
group and a refused school, by design, so the word that fits both stays). The list of keys is in the CHANGELOG, 0.7.2.

### `ui/`: the rule "of students" (FE-329)

Answers of the product manager of 3.12 (PM-30): in Goodo, "группа" / "група" / "group" with no qualifier is the school;
whatever is about the students' groups of a master says "учеников" / "учнів" / "student". So the form that creates a
students' group is "Новая группа учеников" (button "Создать группу учеников"), the school's form stays "Новая группа",
"Удалённые" is "список «Удалённые»" in every line that names it, a line true for a school and for a students' group
(one backend code) says no noun ("Эта сессия недоступна для вас"), and the messages, labels and sheets about a students'
group carry the qualifier; the header of the screen of one group is the group's own name. When velo adds a key about a
students' group, write it so; only a label under the header "Группы учеников" may stay plain. The list of keys, what
was kept and what waits for a decision is in the CHANGELOG, 0.7.3.

## `comms/`: the message templates

The form is the one the profile's `templates/<lang>.yaml` had: `{type: {channel: {field: str}}}`. Since comms 4.4
the velo profile (`comms-profile/`) holds the types only; the words are here.

| channel | fields | notes |
|---|---|---|
| `in_app` | `title`, `body` | the bell; plain text |
| `telegram` | `title`, `body`, `button_text` | `<b>` is the only markup; comms escapes the variables |
| `email` | `subject`, `body` | plain text; no literal links (comms composes no HTML); the one link is `{unsubscribe_url}` |

- Every human type has all three channels. The chat types `msg.*` are pass-through (`{title}`, `{body}`) and have
  `in_app` and `telegram` only.
- E-mail only types: `login.email_code` -- the code letter, **one text for all four purposes** (`verify`, `reset`,
  `link`, `sign_in`): comms sends one template of the type for all of them and a template cannot branch, so the
  words are neutral. Its variables are `{code}`, `{expires_minutes}` and `{link_label}` (empty except for a link,
  otherwise "Telegram @anna": it stands on its own line under the code); and the account notices `account.exists`,
  `account.password_changed`, `account.telegram_linked` (`{telegram_label}`) -- velo's own types (BE-271, BE-272) --
  and `account.email_changed` (the new address as `{new_address:mask_email}`: `anna.k@example.com` ->
  `a***@e***.com`), the one velo does not send yet (BE-270).
- Format: Python `{name}`, no filters. A name velo does not send for the type is printed as the placeholder itself,
  so each type's comment in the sheets lists the variables velo sends.
- YAML trap: a value with braces must be quoted. Every string is double-quoted here. No domains or literal
  links anywhere; the one link is the variable `{unsubscribe_url}` of the mailings, below.
- Mailings: the e-mail of `system.announcement`, `school.practice_published`, `prompt.leave_review`,
  `prompt.leave_feedback` and `prompt.rate_support` ends with a line that links to the app's notification settings,
  `Unsubscribe from Goodo emails like this: {unsubscribe_url}` (ru and uk the same, in their words). `{unsubscribe_url}` is velo's
  variable (BE-276: `<app>/open/notification_settings`); no other type has it, and `in_app` and `telegram` do not
  use it.

### How the Goodo words were set

- "Session" for "practice" in every language and form (the rules of `ui/`); the brand is "Goodo". The terms
  "master" and "curator" are VELO's (the UI keeps them); "school" is "group" (see above). "Occurrence" of a series is "занятие" /
  "заняття" in the UI, so `practice.cancelled_by_curator` says "Отменено занятий" / "Скасовано занять".
- Tone: "вы" / "ви" / "you", as in the UI. Long dash "—", never " -- ". Quotes: «…» in ru and uk, “…” in en.
- ru and en `telegram` equal the VELO profile's sheets plus the `goodo-texts` 0.1.2 overlay, leaf by leaf, with
  these editor's changes: "Open VELO" -> "Open Goodo" (two buttons), the long dash, «» -> “” in en, and
  `prompt.leave_review` names the master as "Мастер: {master_name}" (a name has no instrumental).
- In the account notices ru says "аккаунт" and uk "акаунт" (the UI's word; the profile said "учётная запись"), and
  en `account.password_changed` says the person "was signed out everywhere" instead of "every session was closed":
  in Goodo "session" is a practice.
- This was read by an agent as an editor (30.11), **not by Goodo's people**: see CHANGELOG 0.5.0 for what wants a
  native reader, uk above all.

## Check

`comms validate --texts comms` and `comms validate --profile <velo profile> --texts comms` (comms 4.4), and
`validate-texts` of velo (above). velo CI runs them on the pinned tag.

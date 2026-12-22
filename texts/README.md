# Goodo texts

The Goodo wording for VELO instances: the `texts` slot package (velo `tz-i18n.md` section 7.4;
data only, no code). Four parts, one package, because an instance has ONE `texts` package:

```
primer-package.yaml   schema: 1, contract: "1.2"
ui/ru.json            the UI overrides: only the strings that differ from velo's base catalogs
ui/uk.json            same for uk
ui/en.json            same for en
comms/ru.yaml         the message templates (comms 4.4), ru
comms/uk.yaml         same for uk
comms/en.yaml         same for en
payments/skin.json    the colours and the font of velpay's payment page
payments/logo.svg     its logo
payments/texts/ru.json  its words; uk.json and en.json the same
legal/index.json      the legal documents: id, set, version, date, titles (0.11.26 and later)
legal/<id>/<version>/<lang>.md  their texts
README.md
```

Languages: `ru`, `uk`, `en` -- every language the product has. comms refuses to start when a language the
instance has on lacks a template, so a language is never left out.

## `legal/`: the legal documents

What a person accepts when signing up (the set `user`) and a psychologist in the application (the set `master`). velo shows
the texts as they are and records each consent: who, which document, which version, in which language, when (velo BE-225).

| id | set | ru | uk | en |
|---|---|---|---|---|
| `terms` | user | Условия использования | Умови використання | Terms of Use |
| `privacy` | user | Политика конфиденциальности | Політика конфіденційності | Privacy Policy |
| `master-agreement` | master | Соглашение с психологом | Угода з психологом | Agreement with the Psychologist |

Version `0.1` is a temporary line in every one until the lawyer's texts come.
A version below `1.0` is a draft: velo marks its text as a sample (`legal.viewer.sample` in `ui/`, velo FE-194). The
lawyer's first text comes as `1.0`.

- `index.json` names the documents: `id` (a-z, 0-9, "-"), `set`, `version` (`X.Y`), `effective_from`, a `title` per
  language. `<id>/<version>/<lang>.md` is the text: Markdown, no HTML, no images, one for every sheet of `comms/`.
- **A new version**: a new folder, the new `version` and `effective_from` in the index, the old folder deleted. A text is
  never changed under a version that was released: the consents name the version.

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

### `ui/`: the master's first support topic (FE-401)

Owner decision of 9.12: the first topic of the master's support form, velo's `supportTopics.withdrawal`, reads
"Проблема с оплатой" / "Проблема з оплатою" / "A problem with a payment" in Goodo. This is a wording of the topic, not a
word replaced everywhere: the other withdrawal strings of velo stay. The label belongs to the topic code, so the admin
console shows the same words; the participant's own topic `supportTopics.payment` ("… / транзакцией") is velo's and
stays.

### `ui/` and `comms/`: "client" instead of "student" (FE-480)

Owner decision of 17.12: in Goodo nobody is a "student" (ru ученик, uk учень, en student); the person is a "client"
(ru клиент, uk клієнт, en client), in the UI and in every channel of the messages. This replaces the wording of the
sections "student groups" (FE-322) and "of students" (FE-329) where they say "учеников" / "учнів" / "student": the rule "of students" now reads "of clients", and
the master's groups are "Группы клиентов" / "Групи клієнтів" / "Client groups". The sections stay as the history of the
rule. Keys the package did not override before are added (see `CHANGELOG.md`, 0.11.11); a new velo key that says
"ученик" / "учень" / "student" needs an override here.

In the finance columns of the admin screens "Клиент" / "Клієнт" / "Client" means the payer (the column
`…columns.client`, with the values "Компания" / "Частный"). That is deliberate, not an overlap to fix.

The words were written by an agent as an editor, **not by Goodo's people**: uk above all wants a native reader. Worth a
native read: ru "Приглашение в клиенты" / "приглашает вас в свои клиенты" and the uk and en lines of the same keys.

### `ui/`: a master's education documents (FE-405, FE-406)

The keys (0.11.18) velo reads only from a brand (`frontend/src/locales/brand-keys.json`):

| key | ru | uk | en |
|---|---|---|---|
| `education.title` | Образование и сертификаты | Освіта та сертифікати | Education and certificates |
| `education.status.verified` | Проверено | Перевірено | Verified |
| `education.status.onReview` | На проверке | На перевірці | On review |
| `education.mine.list` | Ваши документы | Ваші документи | Your documents |
| `education.mine.none` | Документов пока нет. | Документів ще немає. | No documents yet. |
| `education.mine.support` | Изменить или добавить документ → Поддержка | Змінити або додати документ → Підтримка | Change or add a document → Support |
| `education.mine.hint.none` | Проверенные документы автоматически появятся в вашей карточке. | Перевірені документи автоматично з’являться у вашій картці. | Verified documents appear on your card automatically. |
| `education.mine.hint.review` | Документы появятся в вашей карточке после проверки. | Документи з’являться у вашій картці після перевірки. | The documents will appear on your card once they are verified. |
| `education.mine.hint.verified` | Проверенные документы уже видны в вашей карточке. | Перевірені документи вже видно у вашій картці. | Your verified documents are already on your card. |
| `education.mine.hint.partial` | Проверенные документы видны в вашей карточке. Остальные появятся после проверки. | Перевірені документи видно у вашій картці. Решта з’явиться після перевірки. | Your verified documents are on your card. The rest will appear once they are verified. |
| `education.viewer.slides` | Документы | Документи | Documents |
| `education.viewer.gone` | Документ больше недоступен | Документ більше недоступний | This document is no longer available |
| `education.viewer.unreadable` | Не получилось показать файл: он повреждён или защищён паролем | Не вдалося показати файл: він пошкоджений або захищений паролем | The file cannot be shown: it is damaged or protected with a password |
| `education.admin.none` | Документов пока нет. | Документів ще немає. | No documents yet. |
| `education.admin.add` | Добавить документ | Додати документ | Add a document |
| `education.admin.verify` | Отметить проверенным | Позначити перевіреним | Mark as verified |
| `education.admin.unverify` | Снять отметку | Зняти позначку | Remove the mark |
| `education.admin.pickFile` | Выбрать файл | Вибрати файл | Choose a file |
| `education.admin.replace` | Заменить файл | Замінити файл | Replace the file |
| `education.admin.replacing` | Новый файл вместо «{name}» | Новий файл замість «{name}» | A new file in place of “{name}” |
| `education.admin.removeConfirm` | Удалить документ «{name}»? Файл не восстановить. | Видалити документ «{name}»? Файл не можна буде відновити. | Delete the document “{name}”? The file cannot be restored. |

### `ui/`: the client's request (FE-483)

Owner decision (FE-483): the request a client keeps in the profile and the psychologist reads (BE-390) has neutral words
in velo -- "Мои цели" / "Цели", since on VELO the topics list holds the former onboarding goals -- and Goodo's words
here: "Мой запрос" / "Мій запит" / "My request" for the client's block, "Запрос" / "Запит" / "Request" as its title on
the psychologist's screens. A new velo key about the request that says "цели" / "цілі" / "goals" needs an override
here. The onboarding question (`auth.onboarding.goals.title`) waits for the exact question of Goodo's questionnaire.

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

## The section `oauth`: the pages of the AI clients' door (comms >= 4.6)

Not a type: the section `oauth` at the end of each sheet holds the texts comms-auth draws on the sign-in and consent
pages of an AI client (comms `deploy/contract/profile.schema.json` `$defs/oauthTexts`; velo BE-359).

- The 15 texts of the page: `title`, `signin_heading`, `signin_telegram`, `signin_email_label`, `signin_email_button`,
  `signin_code_label`, `signin_code_button`, `signin_code_sent`, `signin_retry`, `consent_heading`, `consent_allow`,
  `consent_deny`, `not_in_product`, `nothing_to_grant`, `client_error`; and under `scopes` the text of each right of
  velo's profile (`comms-profile/types.yaml` `oauth.scopes`: `read`, `diary:write`, `bookings:write`), no other --
  comms refuses a text of a right the profile does not declare.
- Every text in every language; plain text (comms escapes it), not blank, no format. `{client}`, the AI client's name,
  may stand in a text of the page alone -- here in `consent_heading`; a text of a right takes no placeholder.
  `signin_retry` shows both after a refused address and after a wrong code.

## `payments/`: the Brand of velpay's payment page

The person who tops up the balance pays on a page of velpay (velpay's contract for products, section 8). The page shows what this directory says; without it the page is neutral (no colours, logo or
words of Goodo). With the option `payments` on and this package given, the directory is required: the machine refuses
the rollout without it (`data-missing`). velo keeps `payments/**` and never reads it; velpay checks it before the
rollout (`accepts.texts`, `python -m app.validate payments <dir>`). The contract of the package is `1.1` for it.

- `skin.json`: `primary`, `background`, `text`, `error` (`#rrggbb`) and `font`, nothing else. No new colour: the values
  are the Goodo palette of `skin/` (ink `#120054`, danger `#B3283F` = `pink.300`) on white. The page draws the button
  in `primary` with the label in `background`, so contrast is ink on white 18.2:1, danger on white 6.4:1, white on ink
  18.2:1 (the check wants 4.5:1). `font` is `system-ui`: velpay loads no font, so Manrope of the app is not there.
  White is the page's own ground; the app's mint-lavender background is not used because `error` on mint is 4.2:1.
- `logo.svg`: the Goodo round mark, the file of `skin/assets/favicon.svg` (2.3 KB, no script, no link). The page shows
  the logo in a 2.5 rem square beside the title, so the mark and not the wide word.
- `texts/<lang>.json`: ru, uk, en, the 26 keys of velpay's neutral set, no more and no less (title, `item_name`,
  choose, total, fee, pay, wait, close, failure, `kind.*` of the four ways to pay, `code.*` of the thirteen refusals).
  A language the invoice asks for and the package lacks gives the neutral English, never another language of Goodo.
  `item_name` is the name of the position on the agent's own form: "Поповнення балансу Goodo" / "Пополнение баланса
  Goodo" / "Goodo balance top-up". Total and fee are labels, the page puts the amount after them ("Разом: 500,00 ₴").
  Same tone as above: "ви" / "вы" / "you", the word "session" is not used (it is a practice in Goodo).
- The words were written by an agent as an editor, **not by Goodo's people**: uk above all wants a native reader.
  The keys are velpay's; a new key or code in a newer contract needs this directory changed with it.
- Check: `python -m app.validate payments texts/payments` in a checkout of velpay (v0.7.0 and later; the selftest with
  `--selftest texts/payments`), and `validate-texts` of velo on this whole directory.

## Check

`comms validate --texts comms` and `comms validate --profile <velo profile> --texts comms` (comms 4.4), and
`validate-texts` of velo (above). velo CI runs them on the pinned tag.

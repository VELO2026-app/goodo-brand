# goodo-brand

The Goodo brand for VELO instances: data packages of the deploy machine
`pridem` (PRIMER-PROTOCOL 1.4, contract 3 rule 10). No code, no instance
values; which version an instance shows is in its passport.

```
skin/     the look -- slot packages.skin of velo (apply: build)
texts/    the wording (ui/), the message templates (comms/), the Brand of velpay's payment page (payments/)
          -- slot texts of velo (FE-280, FE-378)
seeds/    demo data, the set demo -- slot seeds of velo (BE-232)
```

Each subdirectory carries its own `primer-package.yaml`; ONE tag `vX.Y.Z`
versions them together, and every slot of an instance takes this repository
by that tag through `subpath` in the passport (the form of the machine's
reference `primer-blank-brand`; `subpath` is required -- the repository root
is not a package):

```yaml
packages:
  skin:  { repo: git@github.com:VELO2026-app/goodo-brand.git, version: 0.4.0, subpath: skin }
  texts: { repo: git@github.com:VELO2026-app/goodo-brand.git, version: 0.5.0, subpath: texts }  # 0.5.0 and later
  seeds: { repo: git@github.com:VELO2026-app/goodo-brand.git, version: 0.9.0, subpath: seeds }  # 0.9.0 and later
```

The repository is private: the machine reads it with its deploy key.

Version 0.3.0 needs velo >= PR VELO2026-app/velo#175 (new skin tokens, `validate-skin` refuses unknown paths). Version 0.3.1 needs velo >= PR VELO2026-app/velo#203 (contract 2.2: the brand record's `supportMark`; an older velo refuses the field as unknown). Version 0.4.0 needs velo >= PR VELO2026-app/velo#215 (contract 2.3: the mood icon set `assets/mood/`; an older velo refuses the files), deployed before the tag.

Version 0.5.0 adds `texts/`: `ui/<lang>.json` (the UI wording "session", moved here from `goodo-texts` v0.1.2) and
`comms/<lang>.yaml` (the message templates). It needs comms >= 4.4 and the velo of BE-268; `skin/` is the 0.4.0 one
(contract 2.3). An instance has ONE `texts` package, so once the passport takes `texts` from here, `goodo-texts` is
not used any more.

Version 0.5.1 changes `texts/comms/` only: the e-mail of the five mailings ends with an unsubscribe line (the variable
`{unsubscribe_url}`, velo of BE-276). `skin/` is the 0.4.0 one (contract 2.3).

Version 0.6.0 sets two tokens, `velo.fw.label` and `velo.lh.tight` (contract 2.5: the text roles of the Goodo design,
velo FE-298). It needs velo >= PR VELO2026-app/velo#283: an older velo refuses the two tokens as unknown.

Version 0.7.0 adds the brand-record field `layouts` (contract 2.6: `{ "diary": "alt", "analytics": "alt", "checkin": "alt" }`,
the Goodo layout of the diary, analytics and check-in screens, velo FE-303, FE-304, FE-305). It needs velo with contract 2.6:
an older velo refuses the field as unknown.

Version 0.7.1 changes `texts/` only: in Goodo the word "school" is "group" in the UI wording (`texts/ui/`) and in the message
templates (`texts/comms/`), ru, uk and en (velo FE-321). `skin/` is the 0.7.0 one (contract 2.6). It asks nothing of velo:
the package is data, and velo's build does not read `texts/`.

Version 0.7.2 changes `texts/ui/` only: in Goodo the groups of a master's students are "Группы учеников" / "Групи учнів" /
"Student groups", so that the school (which is "group" since 0.7.1) and the students' group are told apart in the
audience of a session and in the master's menu (velo FE-322). `skin/` is the 0.7.0 one (contract `2.6`), `texts/comms/`
the 0.7.1 one. It asks nothing of velo.

Version 0.7.3 changes `texts/ui/` only (velo FE-329, the answers of PM-30): "Удалённые" is a list in every line that names
it, the form of a students' group is "Новая группа учеников" / "Нова група учнів" / "New student group" (the school's form
stays "Новая группа"), and the rule for Goodo: "group" with no qualifier is the school, everything about the students'
groups says "of students". `skin/` is the 0.7.0 one (contract `2.6`), `texts/comms/` the 0.7.1 one. It asks nothing of velo.

Version 0.8.0 sets `velo.tg.bg.keyboard` (contract 2.7: the colour behind the open keyboard, velo FE-346) and drops
`velo.tg.bg.kbd`, which velo no longer reads. It needs velo with contract 2.7: an older velo refuses the new token as
unknown. `texts/` is the 0.7.3 one.

Version 0.9.0 adds `seeds/`: the demo data of Goodo (velo FE-372, BE-232). `skin/` is the 0.8.0 one (contract `2.7`),
`texts/` the 0.7.3 one. The sets are read by a velo with the slot `seeds`.

Version 0.9.1 changes `texts/comms/` only (velo FE-359): the message templates write money in hryvnia ("₴") instead of
euro. It is for an instance with `CURRENCY=uah` (velo BE-295). `skin/` is the 0.8.0 one (contract `2.7`), `seeds/` the
0.9.0 one.

Version 0.10.0 changes `skin/` only (contract 2.8, velo FE-376): the text roles take the values of DSGN-48 (headings,
buttons, badges and labels Bold 700, body and caption Medium 500, buttons and badges at line height 111.1 %, the
badge keeps its height by its own padding, the dashboard action label 15). It needs velo with contract 2.8: an older
velo refuses the new tokens as unknown. `texts/` is the 0.9.1 one, `seeds/` the 0.9.0 one.

Version 0.11.0 adds `texts/payments/` (velo FE-378): the Brand of velpay's payment page, `skin.json`, `logo.svg` and
`texts/{ru,uk,en}.json`, and raises the contract of `texts/primer-package.yaml` to `1.1` (the contract that added
`payments/`). It needs velo from BE-310 (dab449e): that velo reads texts `1.1` and keeps `payments/**`; an older velo
refuses a package of the newer minor. With the option `payments` on the passport takes this tag (or a later one) for
`texts`, else the rollout is refused. `skin/` is the 0.10.0 one (contract `2.8`), `seeds/` the 0.9.0 one.

Version 0.11.1 changes `texts/ui/` only (velo FE-401): the first topic of the master's support form is "Проблема с
оплатой" / "Проблема з оплатою" / "A problem with a payment" instead of velo's withdrawal wording. `skin/` is the 0.10.0
one (contract `2.8`), `texts/comms/` the 0.9.1 one, `texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one. It asks
nothing of velo.

Version 0.11.2 changes `texts/comms/` only (velo FE-421): the message `practice.price_set_by_admin`. It goes with the
velo of BE-346, neither without the other (see CHANGELOG). `skin/` is the 0.10.0 one (contract `2.8`), `texts/ui/` the
0.11.1 one, `texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

Version 0.11.3 changes `texts/ui/` only (velo FE-423, FE-424): the strings velo added since say "session" and
"group" too, the default price in the admin's "Prices and rates" among them. It carries the message of 0.11.2, so it
goes with the velo of BE-346 or later. `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` the 0.11.2 one,
`texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

Version 0.11.4 changes `texts/payments/texts/` only (velo BE-356): velpay's keys `code.too_many_attempts` and
`code.attempt_open` in ru, uk and en. velpay's strict check takes the package from v0.7.0; v0.3.0 to v0.6.0 refuse it.
`skin/` is the 0.10.0 one (contract `2.8`), `texts/ui/` the 0.11.3 one, `texts/comms/` the 0.11.2 one, the rest of
`texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

Version 0.11.5 changes `texts/comms/` only (velo BE-359): the section `oauth` of the sheets, the pages of the AI
clients' door (comms 4.6). It goes with the velo of BE-325 (see CHANGELOG). `skin/` is the 0.10.0 one (contract
`2.8`), `texts/ui/` the 0.11.3 one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.9.0 one.

Version 0.11.6 changes `texts/ui/` only (velo FE-462): three keys velo no longer has are removed. It asks nothing of
velo beyond 0.11.5. `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` the 0.11.5 one, `texts/payments/` the
0.11.4 one, `seeds/` the 0.9.0 one.

Version 0.11.7 changes `texts/comms/` only (velo BE-378): the message `practice.created_by_admin`. It goes with the
velo of BE-373 (see CHANGELOG). The tag v0.11.7 also carries 0.11.6 (FE-462), which has no tag of its own. `skin/` is
the 0.10.0 one (contract `2.8`), `texts/ui/` the 0.11.6 one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.9.0
one.

Version 0.11.8 changes `texts/comms/` and `seeds/` (velo BE-379): the four messages `practice.one_on_one_*` of the
personal session and the addressee of the demo's `one_on_one` session. It goes with the velo of BE-368 (see
CHANGELOG). `skin/` is the 0.10.0 one (contract `2.8`), `texts/ui/` the 0.11.6 one, `texts/payments/` the 0.11.4 one.

Version 0.11.9 changes `texts/ui/` only (velo FE-466): the text of the unblock dialog no longer promises that the person
returns to the students. It asks nothing of velo. `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` and
`seeds/` the 0.11.8 ones, `texts/payments/` the 0.11.4 one.

Version 0.11.10 changes `texts/ui/` only (velo FE-478): three strings of the personal session say "session". It goes
with the velo of FE-478 (see CHANGELOG). `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` and `seeds/` the
0.11.8 ones, `texts/payments/` the 0.11.4 one.

Version 0.11.11 changes `texts/ui/` and `texts/comms/` (velo FE-480): in Goodo nobody is a "student", the person is a
"client" (ru клиент, uk клієнт, en client): 51 strings reworded and 63 keys added that the package did not override.
It asks nothing new of velo. `skin/` is the 0.10.0 one (contract `2.8`), `seeds/` the 0.11.8 one, `texts/payments/` the
0.11.4 one. In the finance columns of the admin, "Клиент" means the payer; that is deliberate. uk above all wants a
native reader.

Version 0.11.12 changes `texts/comms/` and `texts/ui/` (velo BE-398): the messages `practice.edited_by_admin`,
`practice.cancelled_by_admin`, `practice.deleted_by_admin`, and the key `console.companies.note` is removed (velo
BE-365). It goes with the velo of BE-398 (see CHANGELOG). `skin/` is the 0.10.0 one (contract `2.8`), `seeds/` the
0.11.8 one, `texts/payments/` the 0.11.4 one.

Version 0.11.13 changes `skin/` only (velo FE-245, the contrast values of DSGN-37): the text of the "free places" pill
`velo.blue.400` is `#345778` (5.24:1 on the lavender `#D8D2FF`), and the falling delta and the "no places" value
`velo.pink.500` is `#B84257` (5.31:1 on white). White on the green fill `#00AE69` stays (2.89:1, owner decision of
21.12). The contract stays `2.8`; `texts/` is the 0.11.12 one, `seeds/` the 0.11.8 one.

Version 0.11.14 changes `texts/ui/` only (velo FE-483): the client's request says "Мой запрос" / "Мій запит" / "My
request" in the profile and "Запрос" / "Запит" / "Request" on the psychologist's screens, where velo's neutral words
say "goals". It needs the velo of FE-483 (its 3 keys are new there). `skin/` is the 0.11.13 one (contract `2.8`),
`texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

Version 0.11.15 changes `texts/ui/ru.json` only (velo FE-192): a typo in the hint of the session description
("подробнее"). Any velo takes it; `skin/` is the 0.11.13 one (contract `2.8`), the rest is the 0.11.14 one.

Version 0.11.16 changes `texts/ui/` only (velo BE-409): the four texts of the translation quotas -- the mark "Не
переведено: квота" and the button "Перевести" in the admin's support feed, the labels of the two quota settings of the
console. velo's core does not hold them (owner's ruling 22.12: a new interface text of velo lives in the brands only;
velo lists such keys in `frontend/src/locales/brand-keys.json`), so a velo of BE-409 with an older tag shows the keys'
paths. The words are velo's gold ones: Goodo's rules ("сессия", "группа") do not meet them. `skin/` is the 0.11.13 one
(contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

Version 0.11.16 also holds the texts of a master's education documents (velo BE-137, BE-338): the labels of two settings
of the console, the note and the consent of step 3 of the master's application, the fields and messages of a document --
15 keys per language in `texts/ui/`, the same words as velo-brand's. A velo of BE-137 with an older tag shows the keys'
paths; a velo without it already takes the note and the consent of step 3, which its core still has.

Version 0.11.17 changes `texts/ui/` only (velo FE-197): the words of the call screen of a practice on meet, the group
`user.screens.meetCall`, 77 keys per language; the words are velo-brand 0.7.1's with "сессия" for "практика". On a velo
without FE-197 they are dead keys. The rest is the 0.11.16 one.

Version 0.11.18 changes `texts/ui/` only (velo FE-405, FE-406): the 21 texts of the screens that show a master's education
documents -- the master's list, the client's card, the viewer, the console's card. It goes before the velo of FE-405, see
CHANGELOG.

Version 0.11.19 changes `texts/ui/` only (velo FE-197, after its review): the call screen's words for "too early" and, new,
for a call moved to another device. The rest is the 0.11.18 one.

Version 0.11.20 changes `texts/` only (velo BE-372, BE-407): the label of the option `meet` in the console ("Meet",
"Встречи сессий в Meet" / "Зустрічі сесій у Meet" / "Session meetings in Meet" -- velo's core drops it with BE-372) and
three message templates of a session moved from meet to the other service (one to its clients, two to the admins). The velo of BE-372 / BE-407 needs it:
comms refuses a profile type without a template. The rest is the 0.11.19 one.

Version 0.11.21 changes `texts/ui/` only (velo FE-515): the two texts of the comment a master sends with a request to
change methods. The rest is the 0.11.20 one.

Version 0.11.22 changes `texts/ui/` only (velo FE-456): the texts of a company's invite link and QR code on its card in
the console. The rest is the 0.11.21 one.

Version 0.11.23 changes `texts/ui/` only (velo FE-518): the seven texts of the document a master sends with a request to
change methods. The rest is the 0.11.22 one.

Version 0.11.24 changes `texts/ui/` only (velo FE-484): the texts of the admins' note about an employee of a company
(`console.companies.employees.note`) and the hint of the search there. The rest is the 0.11.23 one.

Version 0.11.25 changes `texts/ui/` only (velo FE-448): the texts of the switch of the meetings' platform
(`console.settings.platform`). The rest is the 0.11.24 one.

Version 0.11.26 adds `texts/legal/`, the legal documents of the instance (contract 1.2 of `texts/`). It needs the velo of
BE-225: an older velo refuses the contract. The rest is the 0.11.25 one.

Version 0.11.27 changes `texts/ui/` only (velo FE-194): the texts of the screen of a legal document (`legal.viewer`). The
rest is the 0.11.26 one.

Version 0.11.28 changes `texts/ui/` only (velo FE-505): the texts of a session that goes on at another service when the
call does not work. The rest is the 0.11.27 one.

Version 0.11.29 changes `texts/ui/` only (velo FE-195): the texts of the step of the sign-up where the legal documents
are accepted (`legal.consent`, `legal.signUp`). The rest is the 0.11.28 one.

Version 0.11.30 changes `texts/ui/` only (velo FE-196): the texts of the psychologist's legal documents in the application
(`masterScreens.masterApply.legal`). The rest is the 0.11.29 one.

Version 0.11.38 changes `texts/` (velo BE-422): the option `stream`, a meeting moved to the next service
(`user.screens.practiceMove`), three types of `texts/comms/` under new names; no service of calls is named. It needs the velo
of BE-422, see CHANGELOG. The rest is the 0.11.37 one.

Version 0.12.0 sets `skin/` to contract `2.12` and adds `skin/assets/direction/`: the "Psychology" icon of a direction without
artwork of its own (velo FE-381, DSGN-58). It needs velo with contract 2.12: an older velo refuses the package, so from this
version on every tag of this repository needs that velo.

## TODO

- **Support address** (velo FE-251, contract `2.2`): the address will come from
  the owner. Until then the brand record has no `supportEmail`, and the support
  screens of a Goodo instance show no address line, the same as the core build
  without a package. With the address: `supportEmail` in
  `skin/tokens/brand.tokens.json`, `contract: "2.2"` in
  `skin/primer-package.yaml`, a new tag, then velo raises its CI pin.

Releases are tags; a released tag is never moved -- an instance goes back to
a look by its tag. The format and its checks are defined by the product:
velo `tz-whitelabel.md` §3 / §3.2, engine `frontend/scripts/lib/skin-package.mjs`.

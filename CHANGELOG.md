# Changelog

## 0.12.10 (prepared; the tag waits for the owner)

BE-348 (https://linear.app/velo-space/issue/BE-348): **the reminder three days before a session: to the participant, with the
moment until which he may cancel for nothing, and to the master of a session somebody is booked on.** `texts/comms/` alone;
`skin/`, `texts/ui/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/comms/{ru,uk,en}.yaml`, three new types, each in `in_app`, `telegram` and `email`:
  - `booking.reminder_3d` (`practice_title`, `master_name`, `scheduled_at`, `free_cancel_until`) -- «Сессия через 3 дня» / «Сесія через 3 дні» /
    “Session in 3 days”. The words of the reminder of 24 hours and one line more, in every channel: «Отменить бесплатно можно до
    {free_cancel_until}.» / «Скасувати безкоштовно можна до {free_cancel_until}.» / “You can cancel free of charge until
    {free_cancel_until}.”
  - `booking.reminder_3d_past_deadline` (the same without `free_cancel_until`) -- the same title and words without that line: for an
    instance whose deadline of a free cancellation is over three days before.
  - `practice.master_reminder_3d` (`practice_title`, `scheduled_at`) -- «Ваша сессия через 3 дня» / «Ваша сесія через 3 дні» / “Your session in 3 days”.
- The buttons are the ones of the other reminders.
- Checked with velo's `backend/scripts/check_comms_texts.py` of the BE-348 branch and with `comms validate` v4.6.1: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the commit of BE-348, and the
  instance's passport takes this tag together with that velo: comms refuses a profile type without a template and a
  template of a type the profile does not declare. No pin is raised to this tag before that commit.

## 0.12.9 (prepared; the tag waits for the owner)

FE-562 (https://linear.app/velo-space/issue/FE-562): **the client sees "Психолог" / "Psychologist" instead of "Мастер" /
"Master" on the specialist's profile, after an invite link and on the session page.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, overrides of velo's catalogs:
  `user.screens.masterPublic.{title,role.master}`, `user.screens.practiceDetail.fields.master`,
  `masterScreens.studentJoin.{schedule,restricted.title}`.
- Reworded: `masterScreens.studentJoin.{title,restricted.text}`.
- `user.screens.masterPublic.role.master` is also the name shown when a profile has none, and the master option of the
  group role choice.
- **Order of release.** No velo code change is needed: every key is already in velo's catalogs. The words reach velo's CI
  once velo raises its pin (`.github/brand-skins.json`) to this tag, and an instance once its passport takes the tag.

## 0.12.8 (prepared; the tag waits for the owner)

FE-560 (https://linear.app/velo-space/issue/FE-560), DSGN-83: **the words of the meeting host's music panel and of the status
card above the people.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

All keys are under `user.screens.meetCall.music.` in `texts/ui/{ru,uk,en}.json`.

- New, 37 keys: `collapse`, `intro`, `fileTitle`, `filePhone`, `fileComputer`, `tabText`, `fileLength`, `connected`,
  `notYet`, `change`, `tip.{lead,windowTitle,windowText,orderTitle,orderText}`, `pickTab`, `pickTabAgain`, `sending`,
  `pausedStatus`, `mutedStatus`, `checkSound`, `silentTitle`, `problemTitle.{denied,noSound,unreadable,ended}`,
  `unsupportedTitle`, `unsupportedText`, `strip.{off,live,stopped,lost,muted,noSound}`, `hears.{voice,both,none}`.
- Reworded, 10 keys: `repeat`, `volume`, `tab`, `tabControls`, `paused`, `silent`,
  `problem.{denied,noSound,unreadable,ended}`. The four `problem` lines now say what to do; what happened is in the new
  `problemTitle`.
- Kept: `otherFile`, `tabHint`, `headphones`. A velo with FE-560 reads them no more, an older one does.
- **Order of release.** Tag, then the pin in velo (`.github/brand-skins.json`), then the velo pull request of FE-560, or
  both in one release. A velo with FE-560 over an older tag shows the paths of the new keys in place of words. A velo
  without FE-560 over this tag shows the reworded lines in its old panel, where the four `problem` lines have no title.
- **Passports.** The pin only rules velo's CI. An instance takes its words from the package of its passport (velo
  `docs/delivery.md`): move each passport to this tag no later than the release of FE-560.

## 0.12.7 (prepared; the tag waits for the owner)

FE-559 (https://linear.app/velo-space/issue/FE-559): **the refusal of a curator or an admin who creates a session for a
master while the master's own draft holds that title and time.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `errors.practice_exists_as_draft`.
- **Order of release.** The velo pull request of FE-559 and this tag need no order: a velo that reads the code over an
  older tag shows its generic failure. The words appear once velo raises its pin (`.github/brand-skins.json`) to this tag.

## 0.12.6 (prepared; the tag waits for the owner)

FE-387 (https://linear.app/velo-space/issue/FE-387): **the sessions a company pays for its employee: what is left on the
profile, and who pays on the practice page, in the booking window and on the waitlist screen.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.companySessions.*` and
  `user.screens.companyDue.*`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-387 merges: a velo that reads these keys over an older tag shows the key's path in place of the words.

## 0.12.4 (prepared; the tag waits for the owner)

FE-553 (https://linear.app/velo-space/issue/FE-553) and FE-554 (https://linear.app/velo-space/issue/FE-554): **"Check-in" is
spelled one way in the ru and uk texts, and the refusal of a taken slot in a series is true at creation too.**
`texts/ui/` and `texts/comms/` change; `skin/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk}.json`: `user.screens.checkin.sentNote`, `user.screens.diaryFeed.empty.text`, `console.metrics.checkin`,
  `console.analytics.checkin.lowTitle`.
- `texts/comms/{ru,uk}.yaml`: the title and the subject of `practice.checkin_received`.
- `texts/ui/{ru,uk,en}.json`: `errors.series_slot_taken`. velo refuses with this code both when a series is created and when
  it is published, so the words no longer say "was not published".
- **Order of release.** No new key and no new contract: the tag first, then velo raises its pin
  (`.github/brand-skins.json`). The velo pull request of FE-553 changes the core's own catalogs and needs no tag to build.

## 0.12.3 (prepared; the tag waits for the owner)

FE-555 (https://linear.app/velo-space/issue/FE-555): **the word for a card in the payout queue of the web console.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.finance.withdrawals.card`. velo puts the mask and the
  last four digits of the card after the word.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-555 merges: a velo that reads the key over an older tag shows the key's path in place of the word; the digits stay.

## 0.12.2 (prepared; the tag waits for the owner)

FE-550 (https://linear.app/velo-space/issue/FE-550): **the words of the input limits on the psychologist's screens** (a text
over its limit, a promo code that is too short, an avatar link that is not https). `texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are
untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `common.fieldTooLong` (`{have}`, `{max}`),
  `masterScreens.masterNewPromocode.validation.codeTooShort` (`{min}`), `user.screens.schoolPage.edit.avatarLinkInvalid`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-550 merges: a velo that reads the keys over an older tag shows the key's path in place of the words.

## 0.12.1 (prepared; the tag waits for the owner)

FE-550 (https://linear.app/velo-space/issue/FE-550): **the words under an emptied first name on the profile edit screen.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.firstNameRequired`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-550 merges: a velo that reads the key over an older tag shows the key's path under an emptied first name.

## 0.12.0 (prepared; the tag waits for the owner)

FE-381 (https://linear.app/velo-space/issue/FE-381): **a direction without artwork of its own shows the "Psychology" icon
instead of velo's lotus.** `skin/` alone: contract `2.8` -> `2.12`, new `assets/direction/default.svg` and
`default-small.svg` (DSGN-58). `texts/` and `seeds/` are untouched.

- **Order of release.** velo with contract `2.12` first (the pull request of FE-381 merged and deployed), then the tag, then
  velo raises its pin (`.github/brand-skins.json`) and the passports move. An older velo refuses the package, so no tag from
  this commit on may reach an instance before that velo does.

## 0.11.43 (prepared; the tag waits for the owner)

FE-547 (https://linear.app/velo-space/issue/FE-547): **the words of the host's background music on the call screen of a session.**
`texts/ui/` alone; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.music.` `title`, `forAll`, `start`, `stop`,
  `stopShort`, `pause`, `resume`, `repeat`, `volume`, `file`, `otherFile`, `tab`, `tabPicked`, `tabHint`, `tabControls`,
  `headphones`, `paused`, `notHeard`, `silent`, `problem.` `denied`, `noSound`, `unreadable`, `ended`, `failed`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) together with the screen that reads
  the keys: a velo that reads them over an older tag shows the keys' paths in the host's call.

## 0.11.42 (prepared; the tag waits for the owner)

FE-548 (https://linear.app/velo-space/issue/FE-548): **whether the microphone and the camera are on, under their buttons on
the call screen.** `texts/ui/` alone; `skin/` is the 0.11.13 one (contract `2.8`),
`texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.` `deviceOn`, `deviceOff`.
- `texts/ui/uk.json`: `user.screens.meetCall.devicesShort` gets a soft hyphen. The name is the longest under the buttons
  of a phone and takes two lines there.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), and only then is the velo PR of
  FE-548 merged: with the tag 0.11.41 or older the call screen shows the key path in place of the word.

## 0.11.41 (prepared; the tag waits for the owner)

FE-546 (https://linear.app/velo-space/issue/FE-546): **the words that stand in the Check-in button's place once the check-in
is sent.** `texts/ui/` alone; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.checkin.sentNote`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) together with the screens that read
  the key: a velo that reads it over the tag 0.11.40 or older shows the key's path on a session with a sent check-in.

## 0.11.40 (prepared; the tag waits for the owner)

FE-536 (https://linear.app/velo-space/issue/FE-536): **the words of four new refusals: a slot already taken by another of the
master's sessions, and two refused renames in the admin's catalog.** `texts/ui/` alone; `skin/` is the 0.11.13 one (contract `2.8`),
`texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `errors.` `practice_slot_taken`, `series_slot_taken`,
  `taxonomy_label_taken`, `taxonomy_label_separator`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). With the tag 0.11.39 or older the
  screen shows its own general phrase of the failed action, as before.

## 0.11.39 (prepared; the tag waits for the owner)

FE-522 (https://linear.app/velo-space/issue/FE-522): **the words of the connected stream services on the admin's "instance"
tab.** `texts/ui/` alone; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/`, `texts/legal/`, `texts/payments/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.instance.streams.` `title`, `main`, `reserve`,
  `connected`, `full`, `load` (`{now}`, `{limit}`), `loadNoLimit` (`{now}`), `problems`, `empty`. The sessions counted are
  those running on a service now.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the pull request of FE-522. With
  an older tag the card shows the keys' paths.

## 0.11.38 (prepared; the tag waits for the owner)

BE-422 (https://linear.app/velo-space/issue/BE-422): **the calls of a session name no service: the words of the option `stream` and of a
meeting moved to the next one.** `texts/ui/`, `texts/comms/`; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/payments/` the
0.11.4 one; `seeds/` changes in its comments alone.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.instance.option.stream.` `title`, `hint`;
  `user.screens.practiceMove.` `action`, `lostTitle`, `wait`, `askTitle`, `askText`, `busy`, `inProgress`, `failed`, `refused`,
  `mayCome`, `moved.title`, `moved.text`; `user.screens.practiceLive.unknownCall.` `title`, `text` (a meeting this version of the
  app cannot open); `masterScreens.masterDashboard.meetingNoPlace`; `console.practices.detail.meeting.status.` `no_place`,
  `replaced`, `moved`.
- Removed: `console.settings.platform.*`, `console.settings.instance.option.meet.*` and the hint of the other service's option,
  `user.screens.meetCall.move.*`, `user.screens.meetCall.end.moved.*`, `user.screens.meetCall.entry.*` -- what read them is gone
  with BE-422.
- Changed, over velo's own: `errors.entry_not_joinable`, `user.screens.bookingConfirmed.callNote` (both under new names),
  `user.screens.feedback.gate.notAttended`, `user.screens.practiceLive.notBookedHint` -- no service is named.
- `texts/comms/{ru,uk,en}.yaml`: three types under new names and words, the same variables and buttons:
  `practice.meeting_moved` (to every person booked), `practice.meeting_moved_admins`, `practice.service_busy_admins` (to the admins).
- `README.md`, `CHANGELOG.md`, `skin/README.md`: the services are not named.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the commit of BE-422, and the
  instance's passport takes this tag together with that velo: comms refuses a profile type without a template and a
  template of a type the profile does not declare.

## 0.11.37 (prepared; the tag waits for the owner)

FE-519 (https://linear.app/velo-space/issue/FE-519): **the words of the late cancellations and moves on the admin's card of a session.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.practices.detail.lateChanges.title` (the card of what the
  psychologist cancelled or moved past the deadline), `.cancelled` and `.moved` (the action of one entry). No key of before is
  changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-519 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-519 the
  three keys are dead keys, nothing on screen changes. The velo of FE-519 with an older tag shows the keys' paths in the
  card, which is there only for a session with a late change.

## 0.11.36 (prepared; the tag waits for the owner)

FE-369 (https://linear.app/velo-space/issue/FE-369): **two words of the masters' invite links in the console.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.masters.invites.expired` (a link that ran out) and
  `console.masters.invites.until` (takes `{date}`: the last day of an open one). No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-369 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-369 the
  two keys are dead keys, nothing on screen changes. The velo of FE-369 with an older tag shows the keys' paths beside
  the open and the expired links of the tab "Invitations" of the console's masters.

## 0.11.35 (prepared; the tag waits for the owner)

FE-447 (https://linear.app/velo-space/issue/FE-447): **the words of a practice closed to the viewer: whose it is and how to
get in.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.practiceClosed.` `title`, `students` and `group` (both
  take `{name}`, the master's name in the nominative).
- No key of before is changed. GooDo keeps the secret of a consultation (`closed_practice_reveals_master` is off): a stranger
  still reads `user.screens.practiceUnavailable.text`, and the new words show only if the switch is turned on.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-447 branch: 0 problems.
- **Order of release.** After 0.11.34 (FE-385). The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo
  without FE-447 the three new keys are dead keys. The velo of FE-447 with an older tag shows the keys' paths on that screen,
  and only where `closed_practice_reveals_master` is on: turn it on after the tag is out.

## 0.11.34 (prepared; the tag waits for the owner)

FE-385 (https://linear.app/velo-space/issue/FE-385): **the words of a late cancellation or move of a booked
session by its psychologist.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.lateChange.` `notice` (takes `{hours}`), `agreed`,
  `reason`, `reasonHint`, `moveTitle`, `move`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-385 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-385 the
  six keys are dead keys, nothing on screen changes. The velo of FE-385 with an older tag shows the keys' paths in the
  dialogs, and only where `late_master_change_requires_reason` is on: turn it on after the tag is out.

## 0.11.33 (prepared; the tag waits for the owner)

FE-503, FE-504 (https://linear.app/velo-space/issue/FE-503): **the words beside a practice's link, by whom the link lets in.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.masterPracticeDetail.shareLinkHintBooked`,
  `masterScreens.masterPracticeDetail.shareLinkHintOwn`, `masterScreens.shareMessage.ownTitle`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-503 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-503 the
  three keys are dead keys, nothing on screen changes. The velo of FE-503 with an older tag shows the keys' paths under the
  link and in the copied message.

## 0.11.32 (prepared; the tag waits for the owner)

FE-517 (https://linear.app/velo-space/issue/FE-517): **the words of the host's timer in a meet call.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.timer.` `title`, `start`,
  `pause`, `resume`, `reset`, `minutes`, `less`, `more`, `done`, `left`, `paused`, `onlyYou`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-517 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-517
  the keys are dead keys, nothing on screen changes. The velo of FE-517 with an older tag shows the keys' paths on the
  timer of a call.

## 0.11.31 (prepared; the tag waits for the owner)

BE-319, BE-374 (https://linear.app/velo-space/issue/BE-319): **the labels of two switches of the instance's settings.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.values.field.` +
  `late_master_change_requires_reason.label` and `closed_practice_reveals_master.label`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the BE-319 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without BE-319 the
  two keys are dead keys, nothing on screen changes. The velo of BE-319 with an older tag shows the keys' paths at the two
  switches of the console's settings.

## 0.11.30 (prepared; the tag waits for the owner)

FE-196 (https://linear.app/velo-space/issue/FE-196): **the words of the master's set of legal documents in the
application.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.masterApply.legal.` `title`, `required`. No key of
  before is changed. The rest of the block (its rows, the consent, the failures) has the words of FE-195.
- Checked with velo's `frontend/scripts/validate-texts.mjs`: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-196 the
  two keys are dead keys, nothing on screen changes. The velo of FE-196 with an older tag shows the keys' paths.

## 0.11.29 (prepared; the tag waits for the owner)

FE-195 (https://linear.app/velo-space/issue/FE-195): **the words of the sign-up's step where a person accepts the legal
documents.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the
0.11.20 one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `legal.consent.` `accept`, `version`, `newVersion`, `updated`,
  `empty`, `failed`, `saveFailed` -- the list of the documents with its consent, any form's; `legal.signUp.` `section`,
  `title`, `hint`, `hintEmail`, `continue` -- the step of the sign-up. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-195 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.29`. On a velo without
  FE-195 the twelve keys are dead keys, nothing on screen changes. The velo of FE-195 with an older tag shows the keys'
  paths on the step.

## 0.11.28 (prepared; the tag waits for the owner)

FE-505 (https://linear.app/velo-space/issue/FE-505): **the words of a session that goes on at another service when the call
does not work.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.move.` `action`, `lostTitle`, `wait`,
  `askTitle`, `askText`, the word for a busy service, `inProgress`, `failed`, `refused`, `mayCome` -- the question to the host and its
  refusals, and what a participant is told while the call is down; `user.screens.meetCall.end.moved.` `title`, `text` --
  the session went to the other service. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-505 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.28`. On a velo without
  FE-505 the twelve keys are dead keys, nothing on screen changes. The velo of FE-505 with an older tag shows the keys'
  paths in the question and in the notice.

## 0.11.27 (prepared; the tag waits for the owner)

FE-194 (https://linear.app/velo-space/issue/FE-194): **the words of the screen that shows a legal document in the app.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/legal/` the 0.11.26 one, `texts/comms/` the 0.11.20 one,
`texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `legal.viewer.*` -- `label`, `meta`, `sample`, `newVersion`,
  `newVersionSample`, `failed`, `failedHint`, `unavailable`, `unavailableHint`.
- `texts/README.md`: a version of a document below `1.0` is a draft, and velo marks its text as a sample.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-194 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.27`: on a velo without
  FE-194 the keys are dead keys, nothing on screen changes. The velo of FE-194 with an older tag shows the keys' paths on
  the screen of a document.

## 0.11.26 (prepared; the tag waits for the owner)

BE-225 (https://linear.app/velo-space/issue/BE-225): **the legal documents of the instance, temporary texts until the lawyer's.**
`texts/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/ui/` the 0.11.25 one, `texts/comms/` the 0.11.20
one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.11.8 one.

- `texts/primer-package.yaml`: contract `"1.2"` (it was `"1.1"`).
- `texts/legal/index.json`, new: the documents, each with its id, set (`user` or `master`), version, `effective_from` and
  title in ru, uk and en -- `terms` and `privacy` of the user, `master-agreement` of the psychologist; all of version `0.1`.
- `texts/legal/<id>/<version>/<lang>.md`, new: their texts, nine files, a temporary line each.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of `659a3879` (BE-225): 0 problems.
- **Order of release.** Needs the velo of BE-225: a velo without it reads contract `1.x` up to `1.1` and refuses this
  package before the rollout. The velo of BE-225 takes an older package too, with a warning that there are no documents.
- **A new version of a document** is a new folder and the new `version` in the index; the folder before it goes (one version
  is in force, the texts before it stay in the history of this repository). Consents are recorded by id and version, so a
  text is never changed under a version that was released.

## 0.11.25 (prepared; the tag waits for the owner)

FE-448 (https://linear.app/velo-space/issue/FE-448): **the words of the switch of the meetings' platform.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the
0.11.20 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.platform.*` -- `title`, `hint`, the names of the
  two platforms, `none`, `moving`, `ask`, `askHint`, `onlyNew`, `newAndScheduled`, `saved`, `failed`. `ask` has the plural forms of its
  language.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-448 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.25`: on a velo without
  FE-448 the keys are dead keys, nothing on screen changes. The velo of FE-448 with an older tag shows the keys' paths on
  the card.

## 0.11.24 (prepared; the tag waits for the owner)

FE-484 (https://linear.app/velo-space/issue/FE-484): **the words of the admins' note about an employee of a company.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the
0.11.20 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.companies.employees.note.*` -- `label`, `edit`,
  `editName`, `placeholder`, `erase`, `eraseConfirm`, `saved`, `erased`, `failed`.
- `texts/ui/{ru,uk,en}.json`, `console.companies.employees.search` over velo's own word: the search of a company's people
  finds by the note too (velo BE-392).
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-484 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.24`. On a velo without
  FE-484 the keys of the note are dead keys; the search field already reads the new hint, and that is true since BE-392.
  The velo of FE-484 with an older tag shows the keys' paths at the note.

## 0.11.23 (prepared; the tag waits for the owner)

FE-518 (https://linear.app/velo-space/issue/FE-518): **the words of the document a master sends with a request to change
methods.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the
0.11.20 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.methods.document.` `add`, `title`,
  `hint`, `none`, `upload`, `remove` and `consentRequired`, the optional document of the profile screen. The caption, the refusals
  and the consent are the application's words (`masterScreens.masterApply`), already here.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-518 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.23`: on a velo without
  FE-518 the seven keys are dead keys, nothing on screen changes. The velo of FE-518 with an older tag shows the keys' paths
  at the document.

## 0.11.22 (prepared; the tag waits for the owner)

FE-456 (https://linear.app/velo-space/issue/FE-456): **the words of a company's invite link and QR code on its card in the
console.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.20 one, `seeds/`
the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: 11 keys per language under `console.companies.invite` -- `title`,
  `hint`, `frozen`, `copy`, `copyFailed`, `download`, `downloadFailed`, `change`, `changeConfirm`, `changed`, `changeFailed`.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-456 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.22`: on a velo without
  FE-456 the keys are dead keys, nothing on screen changes. The velo of FE-456 with an older tag shows the keys' paths on
  the card.

## 0.11.21 (prepared; the tag waits for the owner)

FE-515 (https://linear.app/velo-space/issue/FE-515): **the words of the comment a master sends with a request to change
methods.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the
0.11.20 one, `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.methods.comment.label` and
  `user.screens.editProfile.methods.comment.placeholder`, the optional field of the profile screen.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-515 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.11.21`: on a velo without
  FE-515 the two keys are dead keys, nothing on screen changes. The velo of FE-515 with an older tag shows the keys' paths
  at the field.

## 0.11.20 (prepared; the tag waits for the owner)

BE-372, BE-407 (https://linear.app/velo-space/issue/BE-372, https://linear.app/velo-space/issue/BE-407): **the label of
the option `meet` and the words of a session moved to the other service.** `texts/` only; `skin/` is the 0.11.13 one (contract `2.8`), `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one; the rest is the 0.11.19 one.

- `texts/ui/{ru,uk,en}.json`, 2 keys per language, which velo's core drops with BE-372 (what differs between instances
  lives in the brands; velo lists the keys in `frontend/src/locales/brand-keys.json`):
  - `console.settings.instance.option.meet.title`: "Meet" in every language;
  - `console.settings.instance.option.meet.hint`: "Встречи сессий в Meet" / "Зустрічі сесій у Meet" / "Session meetings in Meet" -- the row of
    the option in the console's instance panel.
- `texts/comms/{ru,uk,en}.yaml`: three new types right after `practice.deleted_by_admin` (68 types and the section
  `oauth` in each sheet; the other 65 types and `oauth` unchanged), each with `in_app` (title, body), `telegram` (title,
  body, button_text) and `email` (subject, body); variables `practice_title`, `master_name`:
  - to every person booked on a session its psychologist moved from meet to the other service:
    that it goes on there, press «Войти» (BE-407's words, the app's button);
  - to the admins: the move was made;
  - to the admins: the move was refused, the other service runs another session.
- Checked with velo's `frontend/scripts/validate-texts.mjs` and `backend/scripts/check_comms_texts.py` of the BE-372
  branch: 0 problems.
- **Order of release.** The tag first. The velo of BE-372 / BE-407 names the three types in its profile, and comms
  refuses to start while a type lacks a template in a language the instance has on: that velo needs this tag (and
  velo's CI job "comms texts" checks its profile against the pinned tag). A velo without BE-372 takes this tag: two
  dead keys (warnings), three templates of types it does not send.

## 0.11.19 (prepared; the tag waits for the owner)

FE-197 (https://linear.app/velo-space/issue/FE-197): **two words of the call screen after its review.** `texts/ui/`
only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one,
`texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, the group `user.screens.meetCall.end`:
  - `tooEarly.text`: the app no longer enters by itself when the door opens, it goes back to the check of the camera and
    waits for a press; the old words promised the entry;
  - `replaced.title`, `replaced.text`, new: the person came in from another device, and this one was let go.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-197 branch: 0 problems.
- **Order of release.** The tag first, then velo's FE-197 raises its pin (`.github/brand-skins.json`) to `v0.11.19`. A velo
  without FE-197 shows none of these words.

## 0.11.18 (prepared; the tag waits for the owner)

FE-405, FE-406 (https://linear.app/velo-space/issue/FE-405, https://linear.app/velo-space/issue/FE-406): **the words of
the screens that show a master's education documents.** `texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one,
`texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`, a new root `education`, 21 keys per language, none of them in velo's catalogs:
  - `education.title`, `education.status.*`, `education.mine.*`: the documents screen of the master's profile and the
    section of the client's card;
  - `education.mine.hint.*`: what the statuses mean for the master, word for word the Goodo mockup (uk) and its
    translations: Goodo shows the checked documents to clients, so the words promise it. An instance of Goodo with
    `education_documents_public` off would promise too much;
  - `education.viewer.*`: the scan on the whole screen (its slider's name, a document taken back, a file that cannot be
    shown);
  - `education.admin.*`: the card of the console (add, check, replace, delete).
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-405 branch: 0 problems; `education` is named a dead
  key in each language, by design.
- **Order of release.** The tag first: on a velo without FE-405 the keys are dead keys, nothing on screen changes. Then
  velo raises its pin (`.github/brand-skins.json`) to `v0.11.18`. The velo of FE-405 with an older tag shows the keys'
  paths, only where one of the two education settings is on or a master has documents.

## 0.11.17 (prepared; the tag waits for the customer)

FE-197 (https://linear.app/velo-space/issue/FE-197): **the words of the call screen of a practice on meet.**
`texts/ui/` only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one,
`texts/payments/` the 0.11.4 one. The owner's ruling of 22.12 again: a new text of a velo delivery is written into the brands
only (velo lists the keys in `frontend/src/locales/brand-keys.json`).

- `texts/ui/{ru,uk,en}.json`, the group `user.screens.meetCall`, 77 new keys per language: the check of the camera and
  the microphone, the entry and the wait for the host, the controls and their names for a screen reader, a lost
  connection, leaving and ending for everybody, the end screens (too early, ended, full, too many attempts, changed,
  removed, unavailable, unsupported browser, failed), and the entry block of the practice screen.
  Goodo's rules hold: "сессия" where the gold package says "практика"; "мастер" stays.
  Nothing names the product behind the calls.
- The words are the frontend's draft: the owner let the screen be made before the designer (23.12); she and the PM may
  change them here, without a delivery of velo.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-197 branch: 0 problems.
- **Order of release.** The tag first: on a velo without FE-197 the keys are dead keys (warnings; the machine takes the
  package), nothing on screen changes. Then velo's FE-197 raises its pin (`.github/brand-skins.json`) to `v0.11.17`. The
  other way round a call screen shows key paths instead of words.

## 0.11.16 (prepared; the tag waits for the customer)

BE-409 (https://linear.app/velo-space/issue/BE-409): **the words of the translation quotas.** `texts/ui/` only; `skin/`
is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one, `texts/payments/` the
0.11.4 one. Owner's ruling of 22.12: what differs between instances, the interface texts included, lives in the brands;
velo's core keeps its old strings until BE-411, and a new text of a velo delivery is written into the brands only (velo
lists such keys in `frontend/src/locales/brand-keys.json`).

- `texts/ui/{ru,uk,en}.json`, 4 new keys per language, none of them in velo's catalogs:
  - `adminScreens.adminSupportDetail.translation.quota`: "Не переведено: квота" / "Не перекладено: квота" / "Not
    translated: quota" -- the mark of a user's support message over their day's quota, in the admin's feed;
  - `adminScreens.adminSupportDetail.translation.translate`: "Перевести" / "Перекласти" / "Translate" -- the button
    next to it (the admin's own retry; a failed job keeps velo's "Повторить");
  - `console.settings.values.field.support_translation_daily_limit.label`: "Переводов сообщений в поддержку в день на
    человека" / "Перекладів повідомлень у підтримку на день на людину" / "Support message translations per person a
    day";
  - `console.settings.values.field.bio_translation_daily_versions.label`: "Переводов «О себе» в день на мастера" /
    "Перекладів «Про себе» на день на майстра" / "“About” translations per master a day".

  The words are velo's gold ones (owner 22.12: the wording of a brand's texts is the brand's; Goodo's rules -- "сессия"
  for "практика", "группа" for "школа" -- do not meet these strings, and Goodo keeps "мастер" and "О себе"). No hint for
  the two settings, as their neighbour `transcription_daily_limit` has none. The groups go where velo's catalogs have
  them (`adminSupportDetail` next to `adminSupport`, `console.settings.values` after `console.settings.instance`).
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the BE-409 branch: 0 problems, 21 warnings -- the 9 dead
  keys of 0.11.15 and the four new keys in each language (velo's catalogs do not hold them, by design, until velo
  BE-411).
- **Order of release.** The tag first: on a velo without BE-409 the keys are dead keys (warnings; the machine takes the
  package), nothing on screen changes. Then velo's BE-409 raises its pin (`.github/brand-skins.json`) to `v0.11.16`. The
  instance passport takes this tag together with that velo: the velo of BE-409 with an older tag shows the four keys'
  paths.

BE-137, BE-338 (https://linear.app/velo-space/issue/BE-137, https://linear.app/velo-space/issue/BE-338): **the words of
a master's education documents** -- the diplomas and certificates of the application. `texts/ui/` only, in the same
version.

- `texts/ui/{ru,uk,en}.json`, 15 keys per language:
  - `console.settings.values.field.education_document_required.label` and
    `console.settings.values.field.education_documents_public.label`: the labels of the instance's two settings,
    "Документ об образовании обязателен в заявке" and "Клиенты видят проверенные документы об образовании". No hint;
  - `masterScreens.masterApply.step3.privacyNote` and `masterScreens.masterApply.step3.docsConsent`: the note and the
    consent of step 3 of the application. velo's own words promised an encrypted storage and the deletion of an
    identity document that is no longer asked for (owner's ruling 93); the velo of BE-137 drops them from its core;
  - `masterScreens.masterApply.document.*`, 11 keys: the caption's three fields (title, institution, year), the name of
    the delete button (`{name}` -- the document's title) and the seven messages of the form.

  The words were approved by the owner (22.12). They are the same as velo-brand's: Goodo's rules ("сессия" for
  "практика", "группа" for "школа", "клиент" for "ученик") do not meet these strings.
- Checked with velo's `frontend/scripts/validate-texts.mjs`, the texts of BE-409 included: 0 problems; 30 warnings on
  `deploy-machine` (`4ba0eaec`), 36 on the BE-137 branch -- dead keys, by design. No other key is changed.
- **Order of release.** The same tag. On a velo without BE-137, 13 of the 15 keys are dead keys; the two of `step3` are
  still in its core, so its step 3 shows the new note and consent while the upload is still closed there. Then velo's
  BE-137 needs this tag in its pin (`.github/brand-skins.json`); that velo with an older tag shows the keys' paths.

## 0.11.15 (prepared; the tag waits for the owner)

FE-192 (https://linear.app/velo-space/issue/FE-192): **a typo in the session form.** `texts/ui/ru.json` only: the hint
of the session description, `masterScreens.createPractice.fields.about`, says "подробнее" (it said "подробее"). No key is
added or removed. `skin/` is the 0.11.13 one (contract `2.8`), the rest of `texts/` the 0.11.14 one, `seeds/` the 0.11.8
one, `texts/payments/` the 0.11.4 one.

## 0.11.14 (prepared; the tag waits for the owner)

FE-483 (https://linear.app/velo-space/issue/FE-483): **the client's request is a "request" in Goodo.** `texts/ui/`
only; `skin/` is the 0.11.13 one (contract `2.8`), `texts/comms/` the 0.11.12 one, `seeds/` the 0.11.8 one,
`texts/payments/` the 0.11.4 one. Owner decision (FE-483): velo's own words for the request are neutral (on VELO the
topics list holds the former onboarding goals, so velo says "goals"); Goodo's words are here.

- `texts/ui/{ru,uk,en}.json`, 3 new keys per language, all of them new in velo with FE-483:
  - `user.screens.editProfile.request.title`: velo "Мои цели" / "Мої цілі" / "My goals" -> **"Мой запрос" / "Мій
    запит" / "My request"** (the block of the client's profile edit);
  - `user.screens.editProfile.request.hint`: velo "Их видят мастера, к которым вы записываетесь" -> **"Его видят
    мастера, к которым вы записываетесь" / "Його бачать майстри, до яких ви записуєтеся" / "Masters you book with can
    see it"** (shown only where the instance lets masters see the request, `master_sees_client_request`);
  - `masterScreens.clientRequest.title`: velo "Цели" / "Цілі" / "Goals" -> **"Запрос" / "Запит" / "Request"** (the
    title of the request on the psychologist's screens: the check-ins of a session, the client's card, the
    participants at the computer).
- Not changed: the onboarding question `auth.onboarding.goals.title` -- the exact question of Goodo's questionnaire is
  not given yet (BE-390 ruling 77: it goes here when it is).
- **Asks of velo.** The 3 keys exist only in the velo of FE-483 (PR in `deploy-machine`). A velo without them reports
  them as dead keys (`validate-texts.mjs`: warnings, 0 problems). Checked with `validate-texts.mjs` of the FE-483
  branch: 0 problems, 9 warnings -- the same 9 dead keys as on `main` without this change.
- **Order of release.** Merge velo FE-483, then tag `v0.11.14`, then a velo PR raises the pin
  (`.github/brand-skins.json`), then the instance passport moves its `texts` slot to this tag after that velo is
  deployed.

## 0.11.13 (prepared; the tag waits for the owner)

FE-245 (https://linear.app/velo-space/issue/FE-245): **the Goodo status colors hold WCAG AA contrast**, with the
designer's values of 15.12 in DSGN-37 (https://linear.app/velo-space/issue/DSGN-37), approved by the owner on 21.12.
`skin/` only; the contract stays `2.8`. `texts/` is the 0.11.12 one, `seeds/` the 0.11.8 one, `texts/payments/` the
0.11.4 one.

- `skin/tokens/skin.tokens.json`: `velo.blue.400` `#70A8C8` -> `#345778`, the text of the "free places" pill on the
  lavender `velo.blue.100` `#D8D2FF` (1.79:1 -> 5.24:1); `velo.pink.500` is new, `#B84257` (velo's core keeps
  `#d66674`), the falling delta of the statistics and the "no places" value on white (3.49:1 -> 5.31:1). The analytics
  color `velo.analytics.neutral` keeps `#70A8C8`: it is its own token.
- White on the green fill `#00AE69` (the booking button "Записатися", the success toast) stays at 2.89:1: owner
  decision of 21.12; velo's accessibility check lists it as a decision.
- Checked with velo's `frontend/scripts/validate-skin.mjs` of `deploy-machine` (`5f581234`): 0 fails, 0 warnings.
  velo's axe check (`frontend/e2e/a11y/`) on a build of this package with the velo of FE-252, on a seeded backend: 97
  screens, 0 open violations with the allowlist of that velo.
- **Order of release.** The package is read by the velo of today (contract `2.8`). Tag `v0.11.13`, the PR of FE-252
  raises velo's pin (`.github/brand-skins.json`), then the instance passport moves to this tag after that velo is
  deployed.

## 0.11.12 (prepared; the tag waits for the customer)

BE-398 (https://linear.app/velo-space/issue/BE-398): **the psychologist hears that an administrator changed their
session, cancelled it or deleted their draft.** `texts/comms/` and `texts/ui/`; `skin/` is the 0.10.0 one (contract
`2.8`), `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4 one.

- `texts/comms/{ru,uk,en}.yaml`: three new types right after `practice.created_by_admin` --
  `practice.edited_by_admin`, `practice.cancelled_by_admin`, `practice.deleted_by_admin` (65 types and the section
  `oauth` in each sheet; the other 62 types and `oauth` unchanged), each with `in_app` (title, body), `telegram`
  (title, body, button_text) and `email` (subject, body). Variables: `practice_title`, `scheduled_at`, and
  `cancelled_count` for the cancellation, whose line is in every channel, as in `practice.cancelled_by_curator`.
  "Session" for "practice", the brand "Goodo" in the letter's last line, as in the other sheets; the administrator is
  not named, nor a group. The words were approved by the owner (21.12, the backend line's ruling 83).
- `texts/ui/{ru,uk,en}.json`: the key `console.companies.note` is removed. velo's BE-365 keeps a company's requisites
  on the server in every build, the demo build's note went with the demo, and velo's catalog no longer has the key;
  `console.companies.noteClosed`, the note under the table in every build, stays as this package words it.
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against velo's
  profile and texts contract of BE-398 (the three types added): `comms validate --profile <that profile> --texts
  texts/comms --languages en,ru,uk` says "good", `check_comms_texts.py` finds 0 problems. Against velo's profile of
  `61da9ba5` (no such types) `check_comms_texts.py` refuses each template in each language (`not a type of the
  profile`); that velo of BE-398 with the package 0.11.11 is refused too (`no template`). velo's
  `frontend/scripts/validate-texts.mjs` of BE-365: 0 problems; with 0.11.11 it names `console.companies.note` a dead
  key in each language.
- **Order of release.** The types come with velo's BE-398. Tag `v0.11.12`, then BE-398 raises velo's pin
  (`.github/brand-skins.json`, tag and sha) in the same commit as the types: either one without the other leaves
  velo's CI `comms-texts` red. The instance's passport takes this tag together with that velo.

## 0.11.11 (prepared; the tag waits for the owner)

FE-480 (https://linear.app/velo-space/issue/FE-480): **Goodo says "client", not "student".** `texts/ui/` and
`texts/comms/` only; `skin/` is the 0.10.0 one (contract `2.8`), `seeds/` the 0.11.8 one, `texts/payments/` the 0.11.4
one. Owner decision of 17.12: for psychological help the word "student" does not fit; "My students" is "My clients".

- Words, per language: ru ученик/ученики/учеников -> клиент/клиенты/клиентов; uk учень/учні/учнів -> клієнт/клієнти/
  клієнтів; en student/students -> client/clients. Cases follow the stem (ученикам -> клиентам, учнем -> клієнтом).
- `texts/ui/{ru,uk,en}.json`: 51 strings that the package already had are reworded ("Группы клиентов" / "Групи
  клієнтів" / "Client groups", the system group "Клиенты", the unblock and block texts, the group errors).
- `texts/ui/{ru,uk,en}.json`: 63 keys are new in each language, because the package did not override them and velo's
  catalog says "ученик" / "учень" / "student" there: `masterScreens.masterStudents.*` ("Мои клиенты"),
  `masterScreens.masterGroups.systemNames.students`, `masterScreens.masterStudentProfile.*`, `masterScreens.personal.*`,
  `masterScreens.personalLink.*`, `masterScreens.shareMessage.*`, `masterScreens.studentInvite.*`,
  `masterScreens.studentJoin.*`, `masterScreens.masterChat|masterMessages|masterGroupDetail|masterSummary|
  masterNotifications`, `errors.addressee_*`, `practice.audience.students`, `school.students`, `shared.groups.autoMove`,
  `masterScreens.createPractice.audience.allMyStudents`, `masterScreens.masterGroups.empty.text`,
  `user.screens.practiceUnavailable.text`, `user.screens.school*` and `user.screens.masterPublic.role.student`, and four admin
  keys (`adminScreens.adminMasters.studentsStat`, `console.masters.actions.copyStudentsLink`,
  `console.masters.newPractice.noGroups`, `console.masters.newPractice.students`). The plural keys keep their three forms.
- `texts/comms/{ru,uk,en}.yaml`: the review request ("help other clients") and the notice that a group member became a
  client of the group, in the three channels each.
- Keys, placeholders and the plural separators are unchanged; "компания" for B2B and "группа" are not touched.
- uk comms: "перевів вас у клієнти" (у, not в) in the three channels of `school.member_demoted`. en: "Search for a
  client", "Create the first client group".
- **Asks of velo.** All 63 new keys exist in velo's catalogs (`deploy-machine`, checked with `validate-texts.mjs`: 0
  problems); a velo without one of them reports an unknown key. No new key is needed from velo.
- In the finance columns of the admin "Клиент" means the payer; kept on purpose.
- Not changed: `seeds/demo.json` (the field names `students` / `student` are data keys, not shown text).

## 0.11.10 (prepared; the tag waits for the orchestrator)

FE-478 (https://linear.app/velo-space/issue/FE-478), the Goodo part of velo's PR #455: **the personal session says
"session".** `texts/ui/` only; `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` and `seeds/` the 0.11.8 ones,
`texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`: three keys under `masterScreens.personal`. `heroFor` and `heroNobody` are the line in the
  card of a personal session on the psychologist's screen. `toggle` is the label of the personal switch in the form,
  which says the noun in Goodo ("Личная сессия" / "Особиста сесія" / "Personal session").
- The other strings of the personal session, its link and the share message were compared with velo's catalogs: none
  says "practice" without an override already.
- **Order of release.** `heroFor` and `heroNobody` are new in velo's PR #455: that PR raises velo's pin to this tag.
  `validate-texts.mjs` of a velo without them does not know the two keys.

## 0.11.9 (prepared; the tag waits for the orchestrator)

FE-466 (https://linear.app/velo-space/issue/FE-466), the Goodo part of velo's PR #439: **the unblock dialog no longer
promises a return to the students.** `texts/ui/` only; `skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` and
`seeds/` the 0.11.8 ones, `texts/payments/` the 0.11.4 one.

- `texts/ui/{ru,uk,en}.json`: `masterScreens.masterStudentProfile.unblockText` says that the person will see the
  sessions again, and that someone who came only through the link becomes a student again by opening the link again.
  Before, it promised the group "Students" and booking, which is not true for a link-only student.
- No key is added or removed. It asks nothing of velo beyond 0.11.8.

## 0.11.8 (prepared; the tag waits for the owner)

BE-379 (https://linear.app/velo-space/issue/BE-379), for BE-368: **the personal session -- its four messages, and the
demo's personal session has an addressee.** `texts/comms/` and `seeds/`; `skin/` is the 0.10.0 one (contract `2.8`),
`texts/ui/` the 0.11.6 one, `texts/payments/` the 0.11.4 one.

- `texts/comms/{ru,uk,en}.yaml`: four new types right after `practice.created_by_admin`, in this order:
  `practice.one_on_one_assigned` (to the addressee; `master_name`, `practice_title`, `scheduled_at`),
  `practice.one_on_one_requested` (to the psychologist, a request by the one-time link; `requester_name`,
  `practice_title`, `scheduled_at`), `practice.one_on_one_declined` and `practice.one_on_one_expired` (to the person
  who asked; `master_name`, `practice_title`). 62 types and the section `oauth` in each sheet; the other 58 types and
  `oauth` unchanged. Each with `in_app` (title, body), `telegram` (title, body, button_text) and `email` (subject,
  body). "Personal session" where VELO says "тет-а-тет", "Open session" on the buttons that open it, the brand "Goodo"
  in the letter's last line, as in the other sheets. The words were approved by the owner (15.12).
- `seeds/demo.json`: the set's one `one_on_one` session ("One to one: breath session", master `daniel`) gets
  `"addressee": "emma"`; it still has no bookings -- the addressee is shown the session before booking it. By velo's
  BE-368 the addressee is one of the master's students: someone of the set who attended a completed session of that
  master; `emma` attended three of `daniel`'s. The other sessions are unchanged; the manifest stays contract `"1.0"`.
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against a copy of
  velo's profile and texts contract at `99fc35cd` with the four types added in the form of `practice.created_by_admin`:
  `comms validate --profile <that profile> --texts texts/comms --languages en,ru,uk` says "good",
  `check_comms_texts.py` finds 0 problems. Against velo's profile as it is both refuse the four templates in each
  language. The same copy against the sheets of `v0.11.7`: `check_comms_texts.py` says `no template` for each type and
  language, while `comms validate` says "good" -- it does not see a type without a template. The set: velo's
  `scripts/seed.py --validate` at `99fc35cd` finds it clean.
- **Order of release.** The four types come with velo's BE-368. Tag `v0.11.8` and velo-brand's `v0.6.5`, then BE-368
  raises velo's pins of both brands (`.github/brand-skins.json`, tag and sha) in the same commit as the types: with a
  velo whose profile lacks them, velo's CI refuses this package (`<lang>/practice.one_on_one_*: not a type of the
  profile`); with the velo of BE-368 and an older package of either brand, velo's CI is red too (`no template`), while
  `comms validate` passes. A velo before BE-368 seeds this set and does not read `addressee`; by BE-368's rule, its
  velo stops the seeding of a `one_on_one` session without an addressee. The instance's passport takes this tag
  (texts and seeds) together with that velo.

## 0.11.7 (prepared; the tag waits for the owner)

BE-378 (https://linear.app/velo-space/issue/BE-378), for BE-373: **the psychologist hears that an administrator created
and published a session on their behalf.** `texts/comms/` only; `skin/` is the 0.10.0 one (contract `2.8`),
`texts/ui/` the 0.11.6 one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.9.0 one. The tag `v0.11.7` also carries
0.11.6 (FE-462), which has no tag of its own.

- `texts/comms/{ru,uk,en}.yaml`: the new type `practice.created_by_admin`, right after `practice.price_set_by_admin`
  (58 types and the section `oauth` in each sheet; the other 57 types and `oauth` unchanged) with `in_app` (title,
  body), `telegram` (title, body, button_text) and `email` (subject, body). Variables: `practice_title`,
  `scheduled_at`. "Session" for "practice", the brand "Goodo" in the letter's last line, as in the other sheets. The
  words were approved by the owner (15.12).
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against a copy of
  velo's profile and texts contract at `81ad01b8` with the type added in the form of `practice.price_set_by_admin`:
  `comms validate --profile <that profile> --texts texts/comms --languages ru,uk,en` says "good",
  `check_comms_texts.py` finds 0 problems. Against velo's profile as it is (no such type) both refuse the template in
  each language. `comms validate` reads no variables: only `check_comms_texts.py` holds the sheets to the variables
  velo sends.
- **Order of release.** The type comes with velo's BE-373. Tag `v0.11.7`, then BE-373 raises velo's pin
  (`.github/brand-skins.json`, tag and sha) in the same commit as the type: with a velo whose profile lacks it, velo's
  CI refuses this package (`<lang>/practice.created_by_admin: not a type of the profile`); with the velo of BE-373 and
  an older package, velo's CI is red too (`no template`), while `comms validate` passes, so nothing else stops a
  rollout that left the old tag in the passport. The instance's passport takes this tag together with that velo.

## 0.11.6 (prepared; no tag of its own, it goes with the next brand tag)

FE-462 (https://linear.app/velo-space/issue/FE-462): **three keys velo no longer has are gone.** `texts/ui/` only;
`skin/` is the 0.10.0 one (contract `2.8`), `texts/comms/` the 0.11.5 one, `texts/payments/` the 0.11.4 one, `seeds/`
the 0.9.0 one.

- Removed, in the three languages: `adminScreens.adminSchools.emptyNote`,
  the note on the call under `user.screens.practiceDetail`, `user.screens.userProfile.menu.mySchools`. No velo that can take
  a tag with this change has them: they left its base before BE-325, which the package needs since 0.11.5.
- Kept: `user.screens.practiceDetail.notFound`. velo dropped it in FE-447, after BE-325, so a velo between the two
  still shows it.
- No string changes. "Company" stays in Goodo as the name of the B2B client (the owner, 15.12).
- Order of release: nothing beyond 0.11.5's.

## 0.11.5 (prepared; the tag waits for the owner)

BE-359 (https://linear.app/velo-space/issue/BE-359), for BE-325: **the pages comms-auth shows an AI client's person
-- sign-in and consent -- say Goodo's words.** `texts/comms/` only; `skin/` is the 0.10.0 one (contract `2.8`),
`texts/ui/` the 0.11.3 one, `texts/payments/` the 0.11.4 one, `seeds/` the 0.9.0 one.

- `texts/comms/{ru,uk,en}.yaml`: the section `oauth` at the end of each sheet (comms 4.6,
  `deploy/contract/profile.schema.json` `$defs/oauthTexts`): the 15 texts of the page and, under `scopes`, the text
  of each right of velo's profile -- `read`, `diary:write`, `bookings:write`. Not a type: the 57 types are unchanged.
  `{client}`, the AI client's name, stands in `consent_heading` alone. "Session" for "practice", the brand "Goodo",
  "ИИ" / "ШІ" / "AI" as on the "AI connections" screen. The words were approved by the owner (12.12).
- Checked with comms v4.6.0 (`e4a8fe0d`), `comms validate --profile <velo's profile with the section oauth> --texts
  texts/comms --languages ru,uk,en`: "good". The same against the 0.11.4 sheets refuses each of the 18 texts in each
  language (54 lines); against a profile of two of the three rights, the text of the third right in each language.
- **Order of release.** `comms validate` 4.5.0 (the comms of a velo before BE-324) refuses this package: it reads
  `oauth` as a template of a type the profile does not declare. With comms 4.6 (velo BE-324 and later) and velo's
  profile as it is before BE-325 (no section `oauth`), `comms validate` says "good" and the door stays closed. velo's
  CI takes the package with the velo of BE-325 alone: before it, velo's `check_comms_texts.py` says
  `<lang>/oauth: not a type of the profile`; with it, an older package lacks the 18 texts. The pin in velo moves in
  the commit of BE-325, and the instance's passport takes this tag with that velo.

## 0.11.4 (prepared; the tag waits for the owner)

BE-356 (https://linear.app/velo-space/issue/BE-356): **the payment page names the last two refusals of velpay in Goodo's
words.** `texts/payments/texts/` only; `skin/` is the 0.10.0 one (contract `2.8`), `texts/ui/` the 0.11.3 one,
`texts/comms/` the 0.11.2 one, `texts/payments/skin.json` and `texts/payments/logo.svg` the 0.11.0 ones, `seeds/` the
0.9.0 one.

- `texts/payments/texts/{ru,uk,en}.json`: two keys of velpay's closed set, after `code.already_paid` in the order of
  velpay's codes; 26 keys each, the other 24 unchanged. The words were approved by the owner (12.12):
  - `code.too_many_attempts`:
    - ru "Открыто слишком много оплат. Попробуйте позже."
    - uk "Відкрито забагато оплат. Спробуйте пізніше."
    - en "Too many payments are open. Please try again later."
  - `code.attempt_open`:
    - ru "Оплата открывается. Попробуйте ещё раз через несколько секунд."
    - uk "Оплата відкривається. Спробуйте ще раз за кілька секунд."
    - en "This payment is opening. Please try again in a few seconds."

  The English is velpay's neutral English word for word.
- velpay's strict check (`accepts.texts`, `python -m app.validate payments`) takes this package from velpay v0.7.0:
  v0.7.0 and v0.8.0 say "the form is right". v0.6.0 refuses it (`code.attempt_open` is not of its set); v0.3.0 to
  v0.5.0 refuse both keys (v0.1.0 and v0.2.0 have no check of `payments/`). The same check at v0.8.0 refuses 0.11.0
  to 0.11.3, whose `texts/payments/` is one: both keys missing in each language.
- velpay v0.8.0 starts with an older tag too: it takes the Brand as it is and shows the missing key's name in braces on
  the page (`{code.too_many_attempts}`); this tag puts the words there.
- **Order of release.** None against velo or velpay: velo keeps `payments/**` and does not read it (its `validate-texts`
  checks the names only), and velo's pin does not move. The instance's passport takes this tag when it is there.

## 0.11.3 (prepared; the tag waits for the owner)

FE-423 (https://linear.app/velo-space/issue/FE-423) and FE-424 (https://linear.app/velo-space/issue/FE-424): **what
velo added since says "session" and "group" too.** `texts/ui/` only; `skin/` is the 0.10.0 one (contract `2.8`),
`texts/comms/` the 0.11.2 one, `texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

- FE-423, the default price in the admin's "Prices and rates": `console.finance.prices.private.{title,amount,note}`.
  The keys mean the default price since velo's FE-420; before, they named the price of a private consultation. The
  order below keeps the package off such a velo.
- FE-424, 33 more keys (uk 32: its base string of `console.finance.invoices.lines.who` has no such word), against velo
  `cacbbb85`:
  - `console.analytics.charts.{directions.practices,journey.booked}`
  - `console.catalog.{demo.description,extras.practices,practicesCount}`,
    `console.catalog.serviceKinds.{billingNote,held,note}`
  - `console.companies.{note,noteClosed,kind.school,tabs.school,card.to.school,card.retype.school}`
  - `console.finance.demo.practices.{morning,evening}`, `console.finance.invoices.lines.who`
  - `console.masters.{cardTabs.practices,practicesEmpty}`
  - `console.practices.detail.{cancelled.label,participants.snapshotNote,serviceKind.changeLabel}`
  - `console.search.{practices,school,anySchool}`
  - `console.settings.instance.option.{schools.title,schools.hint}` and the hint of the calls, `console.support.user.practices`
  - `errors.service_kind_in_use`
  - `masterScreens.masterPractices.upcoming.{emptyDay.title,emptyDay.text,dayFailed.title}`
- Every string is velo's with the word replaced ("practice" -> "session", "school" -> "group"). One idiom fix:
  `console.catalog.serviceKinds.note` says "sessions and their outcomes" (ru "сессии и их итоги", uk "сесії та їхні
  підсумки"), not "sessions and session outcomes".
- **Order of release.** This tag carries the comms template of 0.11.2, so it has that version's rule: velo's pin and
  the instance's passport take it with the velo of BE-346 or later, not before.

## 0.11.2 (prepared; the tag waits for the owner)

FE-421 (https://linear.app/velo-space/issue/FE-421), for BE-346: **the master hears that an administrator changed the
price of their session.** `texts/comms/` only; `skin/` is the 0.10.0 one (contract `2.8`), `texts/ui/` the 0.11.1 one,
`texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

- `texts/comms/{ru,uk,en}.yaml`: the new type `practice.price_set_by_admin` (57 keys each, the other 56 unchanged) with
  `in_app` (title, body), `telegram` (title, body, button_text) and `email` (subject, body). Variables:
  `practice_title`, `scheduled_at`. No amount: the person opens the session to see the price. "Session" as in every
  template of Goodo.
- **Order of release.** The type comes with velo's BE-346. With a velo whose profile lacks it, `comms validate`
  refuses this package (a template of a type the profile does not declare). With the velo of BE-346 and an older
  package, velo's CI is red (`check_comms_texts.py`: no template) but `comms validate` 4.5.0 passes, so nothing stops a
  rollout that left the old tag in the passport. The pin in velo moves in the commit of BE-346, and the instance's
  passport takes this tag together with that velo.

## 0.11.1 (prepared; the tag waits for the owner)

FE-401 (https://linear.app/velo-space/issue/FE-401): **the first topic of the master's support form is about a
payment, not about a withdrawal** (owner, 9.12). `texts/ui/` only; `skin/` is the 0.10.0 one (contract `2.8`),
`texts/comms/` the 0.9.1 one, `texts/payments/` the 0.11.0 one, `seeds/` the 0.9.0 one.

- `texts/ui/{ru,uk,en}.json`, one new overlay string per language, `supportTopics.withdrawal`: "Проблема с оплатой" /
  "Проблема з оплатою" / "A problem with a payment". velo's base says "Проблема с выводом" / "Проблема з виведенням" /
  "A problem with a withdrawal", and keeps saying it.
- The key is the label of the topic code, so the admin console of Goodo names such a ticket the same way. The code
  `withdrawal` and its category (payments) stay.
- Not changed: the admin's Telegram signal of a new support message. velo's backend writes the topic line of that
  signal itself, in ru and en, and it still says "withdrawal".
- It asks nothing of velo: the package is data, and velo's build does not read `texts/`.

## 0.11.0 (prepared; the tag waits for the owner)

FE-378 (https://linear.app/velo-space/issue/FE-378): **the Brand of velpay's payment page.** `texts/` only: the new
directory `texts/payments/` and `contract: "1.1"` in `texts/primer-package.yaml`. `skin/` is the 0.10.0 one (contract
`2.8`), `seeds/` the 0.9.0 one, `texts/ui/` the 0.7.3 one and `texts/comms/` the 0.9.1 one.

- `texts/payments/skin.json`: primary and text ink `#120054`, background white, error `#B3283F`, font `system-ui`.
  No colour outside the Goodo palette. Contrast: text on background 18.2:1, error on background 6.4:1, the button label
  (background on primary) 18.2:1.
- `texts/payments/logo.svg`: the round mark of `skin/assets/favicon.svg`, 2323 bytes.
- `texts/payments/texts/{ru,uk,en}.json`: the 24 keys of velpay's neutral set, each language whole. `item_name` is
  "Поповнення балансу Goodo" / "Пополнение баланса Goodo" / "Goodo balance top-up".
- Based on velpay's contract for products v0.12, section 8 (the section is the one of v0.9: the revision notes of v0.10 to v0.12 do not touch it). Checked with velpay's own
  `python -m app.validate payments` at v0.3.0 and at main (508dffe): "the form is right", and with velo's
  `validate-texts` on the whole `texts/`: 0 problems.
- Needs velo from BE-310 (dab449e): texts contract `1.1`, slot range `>=1,<1.2`, `payments/**` kept unread. An older
  velo refuses the package, so the passport takes this tag after velo is rolled out.
- With the option `payments` on, the instance's `texts` package must carry `payments/` (contract for products 1.5): the
  passport takes this tag (or a later one) before payments are switched on at Goodo.
- The words were written by an agent as an editor, not by Goodo's people. uk is the one that wants a native reader.

## 0.10.0 (prepared; the tag waits for the owner)

FE-376 (https://linear.app/velo-space/issue/FE-376): **the text roles take the values of DSGN-48.** `skin/` only;
the contract is `2.8`. `texts/comms/` is the 0.9.1 one, `texts/ui/` the 0.7.3 one, `seeds/` the 0.9.0 one.

- `skin/tokens/skin.tokens.json`: headings, titles and buttons are Bold 700 (`velo.fw.heading` was 600), badges and
  labels too (`velo.fw.label` 600 -> 700), body and caption are Medium 500 (new `velo.fw.body`).
- New `velo.lh.control` = 1.111: velo's buttons and badges take the line height of the roles. A button keeps its
  height.
- New `velo.badge.padding.y` = 5.7px: with that shorter line a badge keeps its height, about 27 px (owner, 8.12). A
  badge that was 29 px is 27 px now; a badge whose text wraps to two lines is 42.5 px instead of 50.
- New `velo.dashboard.action.fs` = `{velo.fs.15}`: the call and Check-in labels of the two dashboards are 15.
- Needs velo from the PR of FE-376 (contract `2.8`). An older velo refuses the package, so the instance's passport
  takes this tag after velo is rolled out.

## 0.9.1 (prepared; the tag waits for the owner)

FE-359 (https://linear.app/velo-space/issue/FE-359): **the message templates write money in hryvnia.** `texts/comms/`
only; `skin/` is the 0.8.0 one (contract `2.7`), `texts/ui/` the 0.7.3 one, `seeds/` the 0.9.0 one.

- `texts/comms/{en,ru,uk}.yaml`: "€" becomes "₴" in 11 strings per language (booking confirmation, top-up, withdrawal
  approved and rejected). The sign stands where the app puts it: "₴{amount}" in en, "{amount} ₴" in ru and uk. No
  other word, key or placeholder changes.
- For an instance whose passport says `CURRENCY=uah` (velo BE-295). On an euro instance these templates would name
  the wrong currency: it keeps `texts` of an older tag.

## 0.9.0 (prepared; the tag waits for the owner)

FE-372 (https://linear.app/velo-space/issue/FE-372), the brand's half of BE-232: **the demo data of Goodo moves
into this repository.** `skin/` is the 0.8.0 one (contract `2.7`), `texts/` the 0.7.3 one.

- New package `seeds/` (`primer-package.yaml`: schema 1, contract "1.0"; `README.md`).
- `seeds/demo.json` is velo `backend/scripts/seed_profiles/goodo-demo.json`, byte for byte (velo deploy-machine
  25260a76). Its `_notes` still name the old profile `goodo-demo`; the profile is `demo` here.
- Needs a velo with the slot `seeds` (BE-232). The passport takes `seeds` from this tag; `skin` and `texts` may stay
  where they are.

## 0.8.0 (prepared; the tag waits for the owner)

FE-346 (https://linear.app/velo-space/issue/FE-346): **no mint corners around the keyboard.** `skin/` only; the
contract is `2.7`.

- `skin/tokens/skin.tokens.json`: `velo.tg.bg.keyboard` is `#BFCFE7`, the colour Telegram paints behind the open
  keyboard. Before, that surface kept `velo.tg.bg` (mint `#8EE2C6`, the top of the background) while the keyboard
  stands where the background is blue to lavender. At rest the surface stays `velo.tg.bg`; the header is untouched.
- `velo.tg.bg.kbd` is gone: it was the colour under a dimmed search velo no longer has, and nothing reads it.
- One colour for two corners: the background's own ends at the keyboard's edge differ, so each corner keeps a
  faint difference (CIEDE2000 about 10, from 17 left and 30 right).
- Needs velo from the PR of FE-346 (contract `2.7`). An older velo refuses the package, so the instance's passport
  takes this tag after velo is rolled out.

## 0.7.4 (prepared; the tag waits for the owner)

FE-344 (https://linear.app/velo-space/issue/FE-344) and the Check-in part of FE-332: **the fields on the page have no
rim at rest.** `skin/` only; the contract stays `2.6` (the token below is in the registry of velo since long).

- `skin/tokens/skin.tokens.json`: `velo.border.input.rest` is `transparent`. The text and multi-line fields, the
  search of "Мої учні", the selects, the date and time fields and the comment of Check-in stop drawing a rim at
  rest; the white plate tells them from the page, the 2px ring of `velo.border.input.ring` shows while they have
  focus (tap, click, keyboard) and goes when they lose it, the error ring stays.
- A field on a white card, modal or sheet keeps its rim: velo hands those fields `velo.border.input.on-card` under the
  rest token's name, and this package does not set it.
- Needs velo from the PR of FE-344 (the card, the modal, the sheet and the console card hand the rim down). Before
  that, a pin of this tag would clear the rim of the fields on those surfaces too.
- Not decided here (design question, DSGN): the white plate is 1.33-1.42:1 against the page; WCAG 1.4.11 asks 3:1
  for what tells a field from its surroundings.

## 0.7.3 (prepared; the tag waits for the owner)

FE-329 (https://linear.app/velo-space/issue/FE-329): the answers of the product manager to the five questions of PM-30
(3.12), and the rule they give for Goodo: **"group" with no qualifier is the school; everything about the students'
groups says "of students"** (ru "учеников", uk "учнів", en "student"). The `texts` package only; `skin/` is the 0.7.0
one (contract `2.6`) and `texts/comms/` is the 0.7.1 one.

- The answers. 1: "Удалённые" is a list everywhere, every line that names it. 2: the form that creates a students'
  group is told apart from the form that creates a school. 3: the load toast names the students' groups.
  4 (the faint trace under the header of the profile) and 5 (no "back" button from the school; the tab bar is enough):
  nothing changes, so no string and no key of this release belongs to them.
- `texts/ui/{ru,uk,en}.json`: 40 strings per language, 120 in all (33 are new overlay strings, 7 re-word an overlay
  string that already existed). Key names and placeholders stay.
  - Question 1, "список «Удалённые»" in all the lines that say where a blocked user went:
    `masterScreens.masterStudentProfile.blockMoveText` (the confirmation, the last line that said "группа") and
    `.blockedBanner`, `user.screens.masterPublic.block.doneText`, `user.screens.schoolStudentProfile.toast.blockedHint`
    (they named the list with no noun; uk read "до «Видалені»", a wrong case). ru "переместится в список «Удалённые»",
    uk "до списку «Видалені»", en "the "Removed" list". The name in quotes is spelled "Удалённые", the name velo's backend
    gives the list (`_GROUP_NAME_DELETED`); the base spelled it without the "ё" (and "вёл", "перемещён" in
    `blockedBanner`, now with it).
  - Question 2, the students' group form (velo `MasterGroupCreateView`): `masterScreens.masterGroupCreate.title`
    "Новая группа учеников" / "Нова група учнів" / "New student group", `.submit` "Создать группу учеников" /
    "Створити групу учнів" / "Create student group", and the rest of that form, so that no line of it says plain
    "group": `.validation.enterName`, `.toast.created`, `.toast.createFailed`; and the button that opens it,
    `masterScreens.masterGroups.newAria`. The school form stays "Новая группа" / "Создать группу"
    (`masterSchoolCreate.*`, `masterSchools.create`, `masterSchools.createCta`).
  - Question 3: `masterScreens.createPractice.error.loadGroups` "Не удалось загрузить группы учеников" / "Не вдалося
    завантажити групи учнів" / "Failed to load the student groups", and the same message of the master's own list,
    `masterScreens.masterGroups.toast.loadFailed` (the school's `school.loadFailed` stays "группы").
  - The rule, applied to the lines about a students' group that sit on no heading naming the kind. Messages (toasts,
    errors, validation, confirmations): `errors.group_in_use` (velo's backend raises it only when a students' group is the
    sole audience of a session; a school's delete is never blocked, `schools/service.py`; the second "group" of the
    sentence is "it"), `masterScreens.groupJoin.addedToast` and `.cannotJoin` (the page of the invitation link of a
    students' group; the school's twin is `schoolJoin.*`), `masterScreens.masterGroupDetail.toast.renameFailed`,
    `.toast.deleteFailed`, `.notFound` and `.rename.deleteConfirm` (its first half; see "not decided" below),
    `shared.components.addFailed`, `.removeFailed` and `.pickGroup`. The sheets "add to / remove from a group", which
    `MasterStudentProfileView` opens (its header is "Профиль ученика", it names no group): `shared.groups.addTitle`, `.choose`, `.empty`,
    `.removeToggle`, `.removeTitle`, `.removeCurrent`, `.removeSelected`, `.removeAll`, and the two buttons that open
    them, `masterScreens.masterStudentProfile.addToGroup` and `.removeFromGroup`. The screen of one group
    (`MasterGroupDetailView`): its header is now the group's own name, `masterScreens.masterGroupDetail.rename.title`
    = `{name}` (it was `Группа "{name}"`, which read `Группа "Удалённые"` on the system list and plain "group" on every
    students' group; the key is the header of that screen and nowhere else, the one name serves "Ученики", "Удалённые"
    and the groups a master made), and its labels `.inviteCta`, `.deleteCta`, `.menuAria`, `.fields.namePlaceholder`.
  - Said without the noun, so that one line is true for a school and for a students' group (velo's backend answers one
    code, `not_in_audience`, for both, by design: a stranger must not learn which kind of restriction he met):
    `errors.not_in_audience` "Эта сессия недоступна для вас" / "Ця сесія недоступна для вас" / "This session is not
    available to you", and `user.screens.checkin.restrict.groupOnly` "Вы не в числе тех, кому открыта эта сессия" /
    "Ви не серед тих, кому відкрита ця сесія" / "You are not among those this session is open to".
  - `masterScreens.masterOnboarding.analytics.title` ("AI-аналитика о состоянии группы"): the line under the slide speaks
    of the master's participants, so it is "…о состоянии учеников" / "…про стан учнів" / "…of the students' state".
  - Style: `masterScreens.groupJoin.addedToast` quotes the name «{name}» in ru and uk, as `deleteConfirm` does.
  `validate-texts` of velo (deploy-machine `86f8363a`): 0 problems, 3 warnings, one key in three languages:
  `user.screens.userProfile.menu.mySchools` is a dead key since velo FE-327 removed the profile row (the same warning the
  0.7.2 files give on that velo). It stays: an instance on a velo build from before FE-327 still shows that row, and
  there this overlay string is what reads "Мои группы". Remove it when no instance runs such a build.
- Kept on purpose: the list of the students' groups (`MasterGroupsView`), where the header "Группы учеников" names the kind:
  `masterScreens.masterGroups.empty.title` ("Групп пока нет"; the line under it says "группу учеников"), `.moreGroups`
  (the "show more" pill under the list) and `.search.aria`.
- Not decided, for the product manager (not changed): the system group "Ученики" is still called "группа «Ученики»"
  (`masterStudentProfile.unblockText`, `shared.groups.autoMove`, the second half of `masterGroupDetail.rename.deleteConfirm`),
  while "Удалённые" is now a list; whether "Ученики" becomes "список" too, or stays a group of students, is her call.
  `audience.noGroups` ends "Создайте группу на экране «Группы учеников»": the screen name carries the kind.
- Known, not a text matter: the names of the two system groups ("Ученики", "Удалённые") come from velo's backend in
  Russian whatever the language of the interface, so in uk and en the quoted names of the lines above are the
  translated ones while the list shows the Russian ones (as the base lines already did). In ru, the header of the
  new form and of the list "Группы учеников" is clipped with "…" when the window is 345 px wide or less (`VHeader` keeps
  the title on one line).

**Order of release.** Nothing in velo moves first. The tag `v0.7.3` on `main`, then the pin in velo's
`.github/brand-skins.json` and `docs/delivery.md` (`texts` is not part of the build: matrix and Visual do not change, no
label), then the passport of the instance (the `texts` slot reads `ui/` at run time). Nothing in velo's tests, snapshots or
e2e reads these strings: `frontend/e2e/texts.spec.ts` brings its own overlay, Visual and the e2e builds take `skin/` only,
and the CI of velo reads `texts/comms/` only.

## 0.7.2 (prepared; the tag waits for the owner)

FE-322 (https://linear.app/velo-space/issue/FE-322): the two meanings of "group" in Goodo. Since 0.7.1 the school is
"group" in Goodo, and velo's base already says "group" for a master's group of students. Both stood side by side on the
same screens (the audience of a session, the master's menu and lists). Owner decision of 3.12, option A: only the
students' side gets the word "students"; the school stays "group". The `texts` package only; `skin/` is the 0.7.0
one (contract `2.6`) and `texts/comms/` is the 0.7.1 one.

- `texts/ui/{ru,uk,en}.json`: 9 strings per language, 27 in all (7 are new overlay strings, 2 re-word an overlay string
  that already existed). The students' groups are "Группы учеников" / "Групи учнів" / "Student groups":
  - the master's list and its menu row: `masterScreens.masterGroups.title` and `masterScreens.masterDashboard.myGroups`
    (the base says "Мои группы" / "Мої групи" / "My groups"; the same words stay for the school list,
    `user.screens.userMySchools.title`), and `masterScreens.masterGroups.tabs.groups` (the heading of the group matches
    in the search of that list; the base says "Группы" / "Групи" / "Groups");
  - the audience of a session: `practice.audience.groups` (the base says "Конкретные группы" / "Конкретні групи" /
    "Selected groups"; the school option stays "Группы", `practice.audience.schools`),
    `masterScreens.createPractice.validation.chooseGroup` ("Выберите хотя бы одну группу учеников"), and
    `audience.noGroups` (the empty list; it also names the screen it points to);
  - `user.screens.checkin.restrictGroupNames` ("Вы не состоите в группе учеников «{names}»"): velo fills `{names}`
    with the names of students' groups only (`audience_group_names`), never with a school;
  - `user.screens.masterPublic.block.warning` and `user.screens.schoolStudentProfile.blockText`: "переместится в список
    «Удалённые»" instead of "в группу «Удалённые»" (uk "до списку «Видалені»", en "the “Removed” list"), so "group"
    in the same sentence means the school only.
  `validate-texts` of velo: 0 problems, 0 warnings. The key names and the placeholders stay.
- What stays as it was on purpose: `errors.not_in_audience` and `user.screens.checkin.restrict.groupOnly`. velo's backend
  answers the same code `not_in_audience` for a refused students' group and for a refused school audience, and does
  it by design (a stranger must not learn which kind of restriction he met), so "group" is the one word that is true
  for both; `restrict.groupOnly` is the line shown when no students' group names came with the practice (the school
  case). The student-group screens that name no school (`masterGroupCreate`, `masterGroupDetail`, `shared.groups`,
  `masterStudentProfile`) keep the plain word "group": their heading says what kind it is.
- `texts/README.md`: "ui/: student groups"; README: 0.7.2.

**Order of release.** Nothing in velo moves first. The tag `v0.7.2` on `main`, then the pin in velo's
`.github/brand-skins.json` (`texts` is not part of the build: matrix and Visual do not change, no label), then the
passport of the instance (the `texts` slot reads `ui/` at run time).

## 0.7.1 (prepared; the tag waits for the owner)

FE-321 (https://linear.app/velo-space/issue/FE-321): "group" instead of "school" in Goodo. Owner decision of
3.12. The `texts` package only; `skin/` is the 0.7.0 one (contract `2.6`, no token, asset or file moves).

- `texts/ui/{ru,uk,en}.json`: every string the people read that says "school" now says "group" (ru
  группа/группы/групп, uk група/групи/груп, en group/groups): the profile menu and "My groups", the screens of the
  group, the errors, the confirmations, the notification categories, the admin screens and the console. 116
  strings in ru and uk, 115 in en (the English "already a member" title has no "school"), 10 of them overlay strings that
  already existed (the "session" ones). `validate-texts` of velo: 0 problems, 0 warnings. The key names stay.
- `texts/comms/{ru,uk,en}.yaml`: the same word in the message templates (in_app, telegram, e-mail): the offers and
  transfers, the join, leave, block and unblock notices, the session notices of a group, the cancelled-by-curator
  notice. Only the words of `title`, `body`, `subject` and `button_text` change; the type keys (`school.*`) and the
  variables (`{school_name}`) stay, as do the comments.
  `backend/scripts/check_comms_texts.py --brands`: 0 problems for both brands.
- `texts/README.md`: "ui/: group instead of school".

**Order of release.** Nothing in velo moves first. The tag `v0.7.1` on `main`, then the pin in velo's
`.github/brand-skins.json` (`texts` is not part of the build: matrix and Visual do not change, no label), then
the passport of the instance (the `texts` slot reads `ui/` at run time).

## 0.7.0 (prepared; the tag waits for the owner)

FE-303 (https://linear.app/velo-space/issue/FE-303), with FE-304 and FE-305: the Goodo layout of the diary,
analytics and check-in screens. Contract `2.6`: the brand record gets the field velo added for it.

- `tokens/brand.tokens.json`: `layouts` = `{ "diary": "alt", "analytics": "alt", "checkin": "alt" }`. `alt` is velo's
  neutral name of the alternative layout (no brand name lives in velo's core). velo draws the diary with the
  switch «щоденник / сонник», half-moon dates, curled arrow and dashes, the outlined booking line and the mic
  inside the field; the other two families follow their own tasks. Without the field velo draws `classic`.
- `primer-package.yaml`: `contract: "2.6"`. `skin/README.md`: «Layouts».
- No token, asset or file moves. This branch sits on `feat/type-roles-fe-298` (0.6.0, contract 2.5): 0.7.0 contains both.

**Order of release.** Needs velo with contract 2.6 (VELO2026-app/velo#287: velo refuses the field before it).
velo first, then FE-298's PR and this one, then the tag `v0.7.0` on `main`, then the pin in velo's
`.github/brand-skins.json` (matrix, Visual, `visual-change`: the three families change on Goodo as their screen
tasks land), then the passport.

## 0.6.0 (prepared; the tag waits for the owner)

FE-298 (https://linear.app/velo-space/issue/FE-298): the text roles of the Goodo design (Figma
«Typography · Goodo · DSGN-32»). Contract `2.5`: the package sets the two tokens velo added for it.

- `velo.fw.label` = `600`: the weight of badges and labels (SemiBold; velo's core keeps 400).
- `velo.lh.tight` = `1.111`: the line height of headings and of every text role (111.1 %; velo's core
  keeps 1.3).
- `primer-package.yaml`: `contract: "2.5"`. `skin/README.md`: «Type roles».
- No other token, asset or file moves. `texts/` is the 0.5.1 one.

**Order of release.** Needs velo >= PR VELO2026-app/velo#283 (contract 2.5: velo refuses the two tokens
before it, so a package that sets them cannot be built on an older velo). velo first, then this PR, then
the tag `v0.6.0` on this `main`, then the pin in velo's `.github/brand-skins.json` (matrix, Visual,
`visual-change`: headings tighten and badges turn SemiBold on every screen), then the passport.

## 0.5.1 (prepared; the tag waits for the owner)

FE-280, tail (https://linear.app/velo-space/issue/FE-280): the unsubscribe line in the e-mail of the
mailings. velo's backend (BE-276) puts `unsubscribe_url` in the job of `system.announcement`,
`school.practice_published`, `prompt.leave_review`, `prompt.leave_feedback` and `prompt.rate_support`
(`contracts/comms-texts.yaml` of velo); the address is `<app>/open/notification_settings`, the app's
notification settings (the `/open/` door, FE-287). The look is not touched: `skin/` is the 0.4.0 one,
contract stays `2.3`; the tag moves in velo's `.github/brand-skins.json`, the look, the bundle and the
precache do not.

- `texts/comms/{ru,en,uk}.yaml`: the `email.body` of those five types ends with a blank line and the line
  `Отписаться от таких писем Goodo: {unsubscribe_url}` (ru), `Unsubscribe from Goodo emails like this: {unsubscribe_url}` (en),
  `Відписатися від таких листів Goodo: {unsubscribe_url}` (uk). `in_app`, `telegram`, every `subject` and every other
  type are as in 0.5.0 (56 keys each, unchanged); the comment above each of the five types lists the new
  variable.
- Both the header of the sheets and `texts/README.md` now say: no literal link in any text, the one link is the
  variable `{unsubscribe_url}`.
- **Order of release.** Needs the velo of BE-276 (the job carries `unsubscribe_url`): a velo without it prints a
  name it does not send as the placeholder itself, so the letter would end with the text `{unsubscribe_url}`.
  Tag `v0.5.1` on this `main`, then the pin in velo.

## 0.5.0 (prepared; the tag waits for the owner)

FE-280 (https://linear.app/velo-space/issue/FE-280): the message templates of Goodo, as comms 4.4
reads them from the brand package (the `texts` slot, catalogue `comms/`; velo BE-268). The look is
not touched: `skin/` is the 0.4.0 one, contract stays `2.3`, so the pin in velo's
`.github/brand-skins.json` does not have to move.

- New package `texts/` (`primer-package.yaml`: schema 1, contract "1.0"; `README.md`).
- `texts/comms/{ru,en,uk}.yaml`: 56 keys each, the same set and the same variables as VELO's: 48
  human types x (`in_app`, `telegram`, `email`), three `msg.*` pass-through types, five e-mail
  only types (`login.email_code`, one letter for all four purposes; `account.exists`,
  `account.password_changed`, `account.telegram_linked`, `account.email_changed`).
- Goodo wording: "session" for "practice" in every language and form (ru "сессия", uk "сесія",
  en "session"; the rules of `goodo-texts`), the brand is "Goodo". ru and en `telegram` equal
  `comms-profile/templates/` + the `goodo-texts` 0.1.2 overlay leaf by leaf, apart from the editor's
  changes below. Everything else (uk, `in_app`, `email`, the code letters) was derived from the VELO
  texts by the same rules and **has not been read by Goodo's people**.
- To confirm against the contract `texts` (BE-268) and per-language topic lines: as in velo-brand 0.4.0.
- `texts/ui/{ru,uk,en}.json`: the UI overrides of `goodo-texts` v0.1.2, copied as they are (226 / 226 / 228
  strings; `validate-texts` of velo deploy-machine dc5ba0c5: 0 problems, 0 warnings). An instance has ONE `texts`
  package, so the UI wording had to come here before the passport could take `texts` from this repository; after
  that `goodo-texts` is not used (its `comms/templates/` overlay is not read by comms 4.4). **Until the passport
  moves, leave `texts` on `goodo-texts`.**
- **Editor's pass (30.11, by an agent, not by Goodo's people).** Changes against what was derived from VELO:
  "Open VELO" -> "Open Goodo" (two buttons); the long dash instead of " -- "; «» -> “” in en; the master is named
  as "Мастер: {master_name}" in `prompt.leave_review` (a name has no instrumental); ru "аккаунт" / uk "акаунт" in the
  account notices (the UI's word); en `account.password_changed` says "signed out everywhere" (in Goodo "session"
  is a practice, not a sign-in). Needs a native reader: all of uk; the bell and e-mail wording; the sign-in letter.

**Order of release.** As velo-brand 0.4.0: comms >= 4.4 and the velo of BE-268 first, then tag
`v0.5.0` on this `main`, then the passport.

## 0.4.0 (2026-11-25)

Variant 4 of DSGN-38 (https://linear.app/velo-space/issue/DSGN-38) becomes the
Goodo skin: the look of the native Goodo App (pastel background, 33 px rail),
Goodo's own mood icons, and the brand's own logo instead of the stand-ins.
Three changes in one release, **contract `2.3`**: the old 0.3.2 section below
was never tagged and ships here.

**Order of release.** velo PR VELO2026-app/velo#215 (it reads `assets/mood/`,
contract 2.3) is already in velo's `deploy-machine`; a velo without it refuses
this package (`assets/mood/...: not a file of the skin format`). So: tag
`v0.4.0` on this `main`, then a velo PR raises the pin in
`.github/brand-skins.json` (tag and sha; CI builds and shoots it), then the
instance passport goes last. Without the set (0.3.x) the app draws velo's own
faces.

### Logo (FE-261 №7 and №4, from the designer's Figma vectors)

FE-261 (https://linear.app/velo-space/issue/FE-261): the splash, Welcome and
auth showed a stand-in «GOODO» word and the VELO ring art; the support avatar
and the app icons carried a «G» typeset from Manrope. They are now the
designer's vectors from the Figma file IV92js0q2cBHmHmDxB0zxM, page
«Эксперименты · Goodo»: «Логотип Goodo / индиго» (node 4270:3428), «Логотип
Goodo / белый» (4270:3435), «Знак Goodo / мятный» (4270:3442). The vector paths
are the Figma SVG export, copied as they are; only the wrapper changed (one
`transform` group instead of the export's clip and mask).

- `velo-word-filled.svg` and `velo-word-blue.svg`: the indigo word `#120054`.
  Same box and centre as the stand-in word (402x492 canvas, centre 201, 252;
  299.8 wide in `velo-word-filled.svg`, 166.5 wide in `velo-word-blue.svg`, which
  `VeloLogo` scales 1.8x), so velo's logo calibration is unchanged. Dark, so the
  word reads on the pastel background (the white marks were 1.25:1 there).
- `logo-white.svg`: the white word, same box. The VELO ring that was inside it is
  gone (it was a 318 KB file, now 5 KB).
- `mandala-white.png`, `mandala-blue.png`: fully transparent 492x492 PNGs. The
  logo set must have both ring files (`validate-skin` refuses a half set), but
  the Goodo logo has no ring, so the slot is empty on purpose. The spinning ring
  of the splash is therefore invisible and only the word shows. These were the
  VELO ring art, recoloured; `mandala-white.png` was byte-identical to the golden
  file (the last `validate-skin` warning).
- `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`,
  `apple-touch-icon-180.png`: the mint sign `#A1E0C7` on the ink `#120054`
  (circle for the favicon and the two non-maskable icons, full square for
  the maskable and the touch icon, which stays opaque). The sign is 56 % of the
  side wide; its half diagonal is 0.35 of the side, inside the maskable 80 %
  safe zone (0.4). The favicon is also the support mark (`supportMark: "icon"`).
- Not done here: FE-261 №1 (the onboarding illustrations: the package has no
  `assets/onboarding/` slot content; they come from the designer).
- `validate-skin` (velo `deploy-machine` 359134c9): 0 fail, 0 warn.

### Pastel background and 33 px rail (DSGN-38, was 0.3.2)

See the 0.3.2 section below (PR #5). The known gap it names, white marks on the
pastel background, is closed by the logo above.

### Mood icons (FE-273, PR #6)

FE-273 (https://linear.app/velo-space/issue/FE-273): Goodo's own mood icons in
the check-in and in every other place that shows a mood. Five SVG files and the
contract number; no token or layout change. **The contract is now `2.3`**: the
mood icon set is a new part of the package that a velo reading contract 2.2 or
older refuses (`assets/mood/...: not a file of the skin format`).

- `assets/mood/{bad,low,neutral,good,fire}.svg`: the five icons of the
  check-in scale from the Figma frame «Check-in · вариант 4» (node 4283:2378,
  file IV92js0q2cBHmHmDxB0zxM): a radial glow in the mood's color and the
  hand-drawn face over it. 27-39 KB each, 160 KB in all.
- The lines are `currentColor`: velo draws them in `--velo-primary-dark`, the
  ink `#120054`. In Figma the lines of `good` (dark green `#005409`) and `fire`
  (`#1A1A1A`) have their own colors; they are ink here, one color for all five
  as the task asks. The glow colors stay in the files (they are the mood).
- `viewBox` is the nominal icon box (the Figma frame: 41.6, 51.2 or 64 units);
  the glow runs out of it by 37.5 %, as in the design. velo draws the box at
  the size of the place and lets the glow overflow.
- The files are the Figma export with the coordinates rounded to 0.1 and the
  gradient id renamed to `glow`. Against the original at 3x the render differs
  in at most 19 pixels per icon (each icon is 30 to 70 thousand pixels;
  anti-aliasing), no shape is simplified or dropped. Rounding to 0.01 would
  make the set 65 KB gzip, 0.1 makes it 40 KB.
- `primer-package.yaml`: `contract: "2.3"`.
- `validate-skin` (velo FE-273): 0 fail, 1 warn (the same as 0.3.1).

## 0.3.2 (not tagged; shipped in 0.4.0)

DSGN-38 (https://linear.app/velo-space/issue/DSGN-38): the look of the native
Goodo App (the Calendar screen) on the same velo screens. One asset and one
token; no contract change (the contract stays `2.2`, so this version needs the
same velo as 0.3.1, PR VELO2026-app/velo#203).

- `assets/bg/background.png`: the same mint to lavender gradient as before, with
  a 50 % white veil baked in (pastel). Fitted to the owner's screenshot of the
  Goodo App Calendar: veil t = 0.503, mean absolute error 1.5 of 255 over
  414 thousand background pixels (corners: top left `#C5EFE1`, right edge at
  63 % of the height `#BBBCEA`, bottom right `#C0D2E8`). Size and format are
  unchanged (804x1752, RGBA).
- `tokens/skin.tokens.json`: `velo.rail.pad.x = "33px"` (was the velo default
  24px). The rail is read by MobileLayout, VTabBar, VHeader, CalendarView and
  ChatThreadScreen, so the content and the floating tab bar get the Goodo App's
  336 px content width on a 402 px screen.
- `validate-skin`: 0 fail, 1 warn (the same as 0.3.1).
- Contrast: checked against the darkest and the lightest background pixel under
  every text of eight screens: none below AA, minimum 4.61:1. Known gap: the
  white marks (`logo-white.svg`, `mandala-white.png`) are 1.25:1 on the pastel
  background, so Welcome needs dark variants in those slots (the package already
  has `mandala-blue.png` and `velo-word-blue.svg`; the brand's own logo is still
  to come).

## 0.3.1

FE-261 (https://linear.app/velo-space/issue/FE-261): no «V» in the Goodo
package, and the support conversation's mark is the brand icon, not the VELO
logo set. PM found the VELO letters in the support avatar and on the splash.
Assets plus one brand-record setting; no token or layout change. **The contract
is now `2.2`**: the new field `supportMark` is unknown to a velo that reads
contract 2.1 or older and refused there.

**Order of release: velo needs PR VELO2026-app/velo#203 (it reads `supportMark`,
contract 2.2) before an instance runs this version.** The velo pin in
`.github/brand-skins.json` is raised in that same PR. This is a temporary
stand-in until the brand's own marks arrive: the owner released it as it is.

- Brand record: `"supportMark": "icon"` in `tokens/brand.tokens.json`. The support
  conversation's mark (the header of the support chat at 28 px and the support row
  of the messages list at 40 px) shows the brand's `favicon.svg` instead of the logo
  set. The golden VELO skin does not set it and keeps the logo set there. Splash,
  Welcome and auth do not read it. `primer-package.yaml`: `contract: "2.2"`.
- App icons: `favicon.svg`, `icon-192.png`, `icon-512.png`,
  `icon-maskable-512.png`, `apple-touch-icon-180.png`. The «V» is now a «G»
  in the same colours (mint `#8EE2C6` on ink `#120054`) and the same size
  (40 % of the canvas). `icon-maskable-512.png` keeps the mark inside the 80 %
  safe zone; `apple-touch-icon-180.png` stays opaque (no alpha).
- Wordmark: `velo-word-filled.svg`, `velo-word-blue.svg` and the word inside
  `logo-white.svg` read «GOODO» instead of «VELΘ». Same box and same centre as
  the old word, so velo's logo calibration (`VeloLogo`) is unchanged. The ring
  in `logo-white.svg` is byte-for-byte the old one.
- Both marks are outlines of `assets/fonts/manrope.woff2` (the «G» at weight
  800 plus a 1.6/64 stroke, the word at weight 500). They are placeholders
  until the brand's own marks arrive.
- `mandala-white.png` and `mandala-blue.png` (ring art, no letters) are
  unchanged. `mandala-white.png` is still byte-identical to the golden VELO
  file.
- `validate-skin`: 0 fail, 1 warn (was 2: `velo-word-filled.svg` is no longer
  a golden file). No new golden-identical asset.

## 0.3.0

FE-193 (https://linear.app/velo-space/issue/FE-193): bring the Goodo skin
closer to the designer's mockups (Figma page «Эксперименты · Goodo») and lift
text/background pairs to WCAG AA. Tokens, one font file; no layout change,
no new image assets. Contract stays `2.0`.

**Order of release: merge VELO2026-app/velo#175 first, then tag.** The package
uses velo tokens that exist only after that PR (`validate-skin` refuses an
unknown token path), so 0.3.0 does not build on an older velo. Nothing in the
contract number guards this; the order does.

Overrides of the new velo tokens (velo#175):
- `frost.border`, `frost.border.active`, `frost.bg`, `frost.bg.active`: tab bar
  and composer — ink outline and ink-tinted glass instead of the white frame.
- `control.border`: segment and practice-picker outlines, ink.
- `on.accent`: mint `#8EE2C6` on accent fills (tab-bar disc, active segment,
  composer send), 12.0:1 on ink.
- `picker.bg` transparent, `picker.fg` ink: outlined practice-picker pill.
- `back.button.bg`, `back.button.glass.bg` ink, `back.button.fg` mint.
- `text.on.bg.secondary`, `text.on.bg.muted`: opaque ink for text drawn on the
  screen gradient — 4.7:1 on its darkest lavender zone (82% ink gave 3.9:1).

Look:
- Font: Manrope (SIL OFL 1.1, variable 200-800, Latin + Cyrillic subset,
  38 KB, `skin/LICENSE`); `text.stroke.strong` 0. It stands in for
  Mabry Pro, which needs a licence that allows self-hosting.
- `shadow.glow`, `shadow.glow.sm` none and `shadow.glass` a soft ink shadow:
  the white glow and white glass highlights are not in the mockups.

Contrast (golden palette steps the skin had not covered):
- `text.muted` 50% → 58% ink (4.8:1 on white); `text.secondary` 60% → 67%
  (6.7:1 on white).
- `pink.300` `#B3283F`: white text on danger buttons 2.15 → 6.4:1, text on the
  light pink tint 1.75 → 5.2:1. `pink.700` `#6A1D2A` (error banner title on the gradient, 4.9:1). `glass.pink.40` a light
  tint so the alert banner keeps dark text on a light fill.
- Warning banner lies directly on the gradient (fill: peach-300 at 40%; worst
  case over the darkest lavender, about `#AB95B6`): `peach.700` `#4C2E12`
  (title and icon, was 2.3:1) and `peach.500` `#4A2D10` (body, was 3.8:1),
  both 4.5:1 or better there.
- Success banner (teal-300 glass at 40% over the same zone): `teal.700` `#143D40`
  (title, was 2.0:1) and `teal.600` `#003A06` (body, was 3.5:1, now 5.0:1). `teal.600` is
  a shared step (about 20 consumers: success badge and stat-card text, diary
  card text, three dots and fills); `#005409` → `#003A06` is a slight
  darkening of the same deep green, accepted.

Shared palette steps: `pink.300` and `peach.500` are shared steps, so more than
the targeted text changes. Consumers found by grep and the key screens looked at; accepted:
- `--velo-error` border: crimson instead of pink.
- booking-status dot on the dashboard card (`UserDashboardView`): crimson.
- admin tab-bar badge: white on crimson (6.4:1).
- support topic «tech» icon and support-ticket accents: crimson / brown.
- rating-sheet filled stars (`SupportRatingSheet`): brown `#4A2D10` instead of
  orange — readable, not pretty; the star colour is a design decision.
- «Log an activity» quick card (peach glass): brown text; same decision.
The Goodo palette has no warm accent, so a designed warning/error palette is
the real fix (FE-193 report, designer brief).

Not in the package (needs the owner or the designer): the brand font itself,
real Goodo marks, tab-bar disc and back-button shapes, practice-card layout.

## 0.2.0
Contract 2.0 for velo token generation 2 (FE-150).
## 0.1.1
Mint screen base, machine-form slot example.
## 0.1.0
First Goodo skin package, DTCG from the Goodo App design.

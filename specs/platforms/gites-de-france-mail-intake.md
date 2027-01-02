# Gîtes de France — fill the reservation fiche from the booking e-mail

| Field | Value |
|---|---|
| **Status** | Implemented |
| **Split with** | `guestFlow`: rules 17, 19, 20, 22, 25, 27, 30-34 |
| **Branch** | `feature/plugin-gites-de-france-intake` → **`inte/plugins`** _(created once approved)_ |
| **Plugin id** | `gites-de-france-intake` — not installed by default |
| **Created** | 2026-10-15 |
| **Author** | Adrien |
| **Related PR** | — |
| **Decision page** | [docs/specs/2026-10-15-gites-de-france-mail-intake.html](https://github.com/adn-dev-adrien/guestFlow/blob/master/docs/specs/2026-10-15-gites-de-france-mail-intake.html) |

> **Amended 2026-12-19 (`specs/plugins/plugins-list-detail.md`).** The plugin's card is on its plugin page (Paramètres › Plugins › Gîtes de France), no longer a tab of Intégrations; the gîte numbers are typed in the property sheet, tab Plateformes, through `ctx.propertyIdentifier` (storage unchanged: `giteNumbers`).

---

## 1. Context

A Gîtes de France booking reaches GuestFlow through the iCal feed of gîte 309700
(`reservation.itea.fr/iCal_…`). The feed only carries dates: the import creates a placeholder fiche
(client « Ical Booked », 1 adult, no booking number, empty « Paiement plateforme »). Everything else
has to be copied by hand from the ITEA owner portal (`prop.itea.fr`).

On 2026-10-15 the first fiche was completed this way with `/platform-booking-intake` (dossier 11773 →
réservation 22308), and the money rule was measured on 8 settled dossiers
(`.claude/skills/platform-booking-intake/references/gites-de-france.md`):

```
Montant net propriétaire = Prix location + Options − round(10 % × Prix location)
Brut to type             = Prix location + Options + Taxe de séjour        (frais de dossier excluded)
```

Copying by hand is where the errors come from: three past fiches (Xray, Borealis, Quebec) hold
the guest's « Prix total client » as brut, so their commission silently absorbed the centrale's
booking fees — and the ✓ « cohérent avec le virement » still showed.

Two automatic sources exist:

**A — the booking e-mail.** For every new booking the centrale sends, to `contact@domainesolio.com`,
a mail « Une nouvelle réservation a été effectuée pour votre logement 309700 Domaine Solio ». Real
sample (dossier 11773):

```
Réservation n° 11773-2026            État : Réservation confirmée
Gîte 309700 | Domaine Solio
du 13/11/2026 à partir de 16h00      au 15/11/2026 avant 10h00 (2 nuits)
Réservation effectuée par : IOTA Lucie
8 adultes, 2 enfants et 2 bébés      Pas de chien, pas de chat
lucie.renard@example.com                 0700000001
Détail des suppléments    Forfait ménage ( 1 ) x 1    80.00 €
Montant net de la location 454.00 €  Total des options 80.00 €   Total net : 534.00 €
une taxe de séjour d'un montant de 19.20 € … Nous la reverserons directement à votre mairie
```

It carries everything **except** the guest's postal address and the **gross rent** (it gives the
rent *net of commission*: 454 = 504 − 50).

**B — the ITEA portal.** `prop.itea.fr` shows the full contract (gross rent, address, fees) and offers
a CSV export (« Recherche/Export »). Reading it automatically means GuestFlow storing Adrien's ITEA
password and logging in as him on a third-party portal whose HTML can change at any time. The
« Liste dossiers par mail » tab is not a per-booking feed (yearly recap only).

## 2. Goal

When a Gîtes de France booking arrives, the operator opens a fiche that is already complete — guest,
party, booking number, options and « Paiement plateforme » reconciled to the payout — and only has to
glance at it. When the e-mail cannot settle a figure, the fiche says exactly which one and offers the
choice in one click.

---

## 3. Functional rules

### 3.1 Reading the mailbox

0. **Everything below ships as the plugin `gites-de-france-intake`** (operator requirement,
   2026-10-15): a base installation has none of it — no table, no job, no banner, no setting. The
   core only gains the three generic SDK capabilities of §4.1, inert without a plugin using them.
1. The plugin reads one IMAP mailbox — the one GuestFlow already sends from (`contact@domainesolio.com`,
   same credentials as the SMTP settings) — **read-only**: it never deletes,
   moves or flags a message (it may only remember which `Message-ID`s it has processed).
2. A pass runs **when the calendar brings a Gîtes de France booking**, then every 5 minutes while its fiche
   awaits the mail (`specs/platforms/mail-intake-on-ical-arrival.md`, 2026-12-30; no timer any more).
   « Relever maintenant » in the plugin settings runs one pass on demand. It looks at messages received in the
   last 30 days whose sender is exactly `resa@gdf07.com` (plugin setting, default that address) and whose
   subject/body matches the « nouvelle réservation » template. Anything else is ignored, never stored.
3. Each matching message is recorded once (`Message-ID` unique), with the parsed fields — not the raw
   mail. A message that matches the sender but fails to parse is recorded `status = error` with the
   reason, and shows on the dashboard (rule 14).

### 3.2 Parsing (pure, unit-tested)

4. *(Amended 2026-10-28 by rule 23: values are read per line, not from a flattened text.)* Extracted fields: dossier number (`11773` from `11773-2026`), gîte number, arrival/departure date +
   time, guest « NOM Prénom » → last/first name, adults / children / babies, e-mail, phone, each
   supplement line (label, quantity, amount), « Montant net de la location », « Total des options »,
   « Total net », tourist tax.
5. **Internal consistency is checked before anything else:** net location + total options = total net,
   and the sum of supplement lines = total options, to the cent. A mismatch → `status = error`, nothing
   applied.
6. Phone normalised to the French spaced form (`0700000001` → `07 00 00 00 01`); name in title case
   (`IOTA Lucie` → Lucie Iota); e-mail language `fr`.

### 3.3 The gross rent — the one figure the mail does not give

7. The gross rent `L` is solved from the net rent `N` with the platform's commission rate `r` — the
   existing `platforms.commissionPercent` of Gîtes de France (10 %), the same setting that already
   grosses the tariff up per platform (decided 2026-10-15: a setting, not a constant). The candidates
   are the integers satisfying `L − round(r × L) = N` (round half up, to the euro). A rate of 0 →
   no candidate → the intake is not applied (`error` « Aucun loyer ne donne … net avec la commission de
   la plateforme : vérifier son taux »).
   - **One candidate** → it is used.
   - **Two candidates** (happens when `r × L` lands on ,5 — e.g. N = 454 → 504 or 505) → the fiche is
     filled with everything else and asks the operator to pick one (rule 12). The payout and the
     revenue are already right either way; only the 1 € split between rent and commission is open.
   - **No candidate** → `status = error` (the rate is not 10 % any more — §9 Q3).
8. Then: brut = `L` + total options + tourist tax; « Taxe de séjour retenue » = tourist tax; « Virement
   reçu » = total net; commission = `L` − net rent (= brut − tax − virement), so the fiche's ✓
   « cohérent avec le virement » holds by construction.

### 3.4 Matching and applying

9. A message is matched to **one** reservation: platform Gîtes de France, property mapped to the gîte
   number (plugin setting: a property → gîte-number map, La Granja = 309700), same arrival and departure, not
   cancelled. No match yet → `pending`, retried on every pass (the iCal import may come later). Still
   unmatched after 24 h → shown on the dashboard.
10. **Auto-apply** only onto an untouched placeholder: imported by iCal, never saved by hand (every
    manual save locks the iCal sync, `icalSyncLocked = 1`), brut empty. Applying = the same writes the operator would make: create the
    client (or reuse one with the same e-mail), party (children → « Enfants 2–12 » by default, decided
    2026-10-15), booking number = dossier, options ticked with « Forcer en complément » **off**, the
    « Paiement plateforme » block, then the usual save path (history line « Origine : Mail Gîtes de
    France du <date> »). Beds are suggested as the « Suggérer les lits » button does; no baby cot (`babyBeds` is not written: the guest books it in the app, which brings the property's « Lit bébé » supplement). _(Amended 2026-12-22 by `specs/guest-app/guest-app-baby-bed-offer.md` rule 1: the intake sets no cot; the guest books it in the app.)_
11. A fiche the operator already edited is **never overwritten**: the intake becomes a proposal shown on
    the fiche (rule 12) with « Appliquer » / « Ignorer ».
12. The fiche shows a banner while an intake is open: applied (dismissible), proposal, or rent choice
    (two buttons with the two candidate amounts, the resulting commission under each, and a link to the
    dossier on ITEA).
    *Reading of 2026-11-03 (audit R21, E21-1):* `POST /:intakeId/apply` writes a fiche once. Only the open banner's
    client-side `busy` stood in the way, so a second tab or a lost response on an `applied` intake overwrote the party
    and beds, piled up the custom lines and moved the status back to `needs_rent`. With a rent, a written intake
    (`needs_rent`, `applied`) goes to the rent choice first, as before: only the payment block moves, dismissed or not.
    Then a dismissed intake is refused (`400` « Saisie ignorée »), and a written one without a rent writes nothing and
    answers its status, so a stale tab reloads into the right banner (`needs_rent` used to answer `400` « Loyer hors des
    valeurs possibles »). `proposed` and `error` (a retry) still apply. The auto-apply is untouched: the pass calls
    `apply` directly. Same rule as `airbnb-mail-intake.md` rule 14. Gîtes de France 1.4.9. Test:
    `gites-de-france-intake/tests/reapply-real-core.unit.test.js` (real core).
13. A supplement is put on a catalogue option only when it is the property's cleaning option
    (« Forfait ménage ») at the same price. Any other supplement is not guessed onto the catalogue: it
    becomes a custom line with the centrale's own label and amount, paid to the platform
    (« Forcer en complément » off), and the banner lists it as « Ajouté tel quel ». *(Amended
    2026-10-15 at implementation: the first draft left them out, which would have shifted the
    back-solved accommodation price by their amount.)*
14. Dashboard: one line per intake in `error` or unmatched for > 24 h, linking to the fiche or to the
    settings.
    > **Amended 2026-10-18 (review n5):** a fiche waiting for the operator to choose between two
    > possible rents (`needs_rent`) is listed too — « Dossier 11773 du 14/10/2026 — loyer à choisir sur
    > la fiche · Ouvrir la fiche ». The banner alone could be missed. Plugin `1.1.0`.
15. Applying never sends an e-mail to the guest (the per-template `sendMode` stays as configured;
    the intake does not call any sender).

**Edge cases:**
- The same booking mail arrives twice (forward, resend) → `Message-ID` dedup; a second distinct mail
  for the same dossier → ignored if the first was applied, logged.
- A cancellation or modification mail → not parsed in v1 (Out of scope); the iCal flow already handles
  cancellations.
- Two Gîtes de France fiches on the same dates (impossible on one property) → no auto-apply, error.
- IMAP down / wrong password → the failed pass is logged (`[plugin:gites-de-france-intake] mail
  intake failed`) and retried at the next period; « Tester la connexion » shows the server's answer;
  the iCal flow is unaffected. The mailbox is logged out whatever fails — the connect or the INBOX
  lock included (2026-10-23).
- One intake that throws while it is processed → recorded `error` (« Erreur inattendue : … ») and the
  pass carries on with the next ones. Before 2026-10-23 it stayed `pending`, first in the open list,
  and stopped every later pass there.
- A stay that has already started (start date ≤ today) → `error` « Séjour commencé : fiche à saisir à
  la main », refused **before** the guest's client record is created: the core would refuse the save
  (rule 17) and leave an orphan client otherwise.

16. **Nothing is read before a property is tied to a gîte number.** The first boot of the plugin
    system installs every catalogue plugin on an existing base (specs/plugins/plugins-phase-0-foundation.md
    rules 10–12), so Solio gets this one active at once; until « N° de gîte » is filled for a
    property, the pass stops at « Aucun logement relié à un numéro de gîte » without opening the
    mailbox. A new customer's fresh base installs no plugin at all.
18. *(Fixed at the 2026-10-27 audit.)* A mail for a gîte number **no property is tied to yet** waits
    `pending`, its reason kept (« Aucun logement n’est relié au gîte n°… »), and is retried at every pass
    like a mail whose iCal fiche has not arrived; once the operator fills « N° de gîte », the next pass
    applies it. After 24 h the dashboard line shows that reason instead of « aucune fiche sur ces dates ».
    It used to end in a final `error` that no later pass looked at again (the Airbnb intake already
    waited, `specs/platforms/airbnb-mail-intake.md` rule 11).
21. *(Added 2026-10-28, audit injection #1.)* **An authenticated mail never swaps contact details.** When the
    fiche's current client already has an e-mail or a phone (the iCal placeholder has none), the mail is not
    auto-applied: it becomes a proposal whose banner says « E-mail ou téléphone déjà renseigné sur la fiche »,
    since applying would replace the guest's address with the one in the mail (the later payment and portal mails
    go there). The operator can apply it by hand. Test: `gites-de-france-intake/tests/sender-verification.unit.test.js`.
23. *(Added 2026-10-28, audit finding F4.)* **Field by field, never first match in the text.** The guest types his
    own name, which comes before the party, the contact and the money lines: a name « DUPONT Claire 1 adulte »
    gave 1 adult, and a name carrying « Montant net de la location … Total net … » chose the amounts. The parser
    (amending rule 4, whose « line breaks do not matter » test is replaced) now reads each value on the line its
    label opens (the « picto … » alt texts may prefix it): the name after « Réservation effectuée par : » (at most
    80 characters, no digit, `€`, `@`, `:` or angle bracket), the party on the first « N adultes » line after it,
    the e-mail and phone on a line of their own, the supplements between « Détail des suppléments » and
    « Détail des crédits », and every amount **after** « Détail des crédits ». A label that opens two lines makes
    the mail ambiguous (« Mail ambigu : un libellé apparaît plusieurs fois »). Dates must be real calendar dates,
    the departure after the arrival, the stay at most 120 nights (« Dates du séjour invalides »). A mail flattened
    to a single line is refused. Test: `gites-de-france-intake/tests/mail-injection.unit.test.js`.
24. *(Added 2026-10-28, audit finding F6.)* **A cancelled fiche is never matched.** The match (rule 9) excludes
    `cancelledAt` (the plugin's query now selects it); a cancelled fiche plus its rebooking no longer reads
    « Plusieurs fiches », and a cancelled fiche alone is no longer written to. Test: same file.
26. *(Added 2026-10-28, audit finding F8.)* **An unverified mail never attaches a stay to an existing client.**
    The guest's client is found by e-mail only when the sender was verified (`reuseByEmail: senderVerified` on
    `ctx.core.reservations.update`, SDK 2.13.0); an unverified proposal the operator applies by hand gets a
    client of its own. The client payload also goes through the SDK validation (SDK rule 28). Test:
    `gites-de-france-intake/tests/mail-injection.unit.test.js`.
28. *(Added 2026-10-28, review of PR #849.)* **A refused mail is read again after a plugin update.** A parse failure
    (`parsed` empty, status `error` or `ignored`) is stamped with the plugin version in `parserVersion`; when the
    version differs, the row is dropped and the mail read again, so a later parser fix recovers it. An intake that
    parsed but failed to apply is never re-read, nor is a row the operator dismissed. Same in `airbnb-intake`. Test: same file.

29. **The mail must open with the centrale's sentence** (audit R2 external N4, 2026-10-29). « Une nouvelle réservation a été effectuée pour votre logement N » as the FIRST line naming a « nouvelle réservation », before the « Réservation n° » line (a relayed text sits after it); a mail with another first line is refused. Same delivery assumption as airbnb-mail-intake rule 29: auto-apply needs direct delivery to the trusted server, and is tested on Gmail only. The subject template is not checked (unknown wording, open decision). Test: `gites-de-france-intake/tests/opening-line.unit.test.js`.
35. **Applying a mail keeps the fiche's own lines, planning cards included** (audit R20, E20-1, 2026-11-03): see
    `airbnb-mail-intake.md` rule 35. `stayPatch` starts its options, custom lines and offered ids from
    `ctx.core.reservations.updateBody`, on the first write (`applied` or `needs_rent`), the auto-apply and « Appliquer »;
    the rent chosen later (`paymentPatch`) sends money fields only and was never affected. Gîtes de France 1.4.8 asks
    for `sdk ^2.21.0`. Test: `gites-de-france-intake/tests/card-lines-real-core.unit.test.js` (real core, both paths).
36. **A gîte number is tied to a logement that exists** (audit R42-EXT-L2 class, 2026-11-10). A key of `giteNumbers`
    that names no logement of the core is refused « Logement inconnu. », nothing stored. A key already stored stays accepted, so the line of a logement deleted since never blocks a save. *Why:* the map read any digits as a logement; a phantom key bypassed the read pass's « nothing tied yet » skip and tied a logement created later (ids are AUTOINCREMENT, never reused, but given in order) to a listing nobody chose. Same class as google-vacation-rentals-feed rule 20. Test: `server/src/tests/plugin-settings-unknown-logement.unit.test.js`. gites-de-france-intake 1.4.11. *Reading of 2026-11-10 (audit R43-DB-L1):* the key is the logement's id as the page writes it — a key with leading zeros (« 01 », « 002 ») is refused « Logement inconnu. », nothing stored, where it used to pass as logement 1 through its number while the readers that look a key up as written saw no logement at all; a stored key is exempt exactly as stored. Test: `server/src/tests/plugin-settings-canonical-logement-key.unit.test.js`. gites-de-france-intake 1.4.12.
37. **The operator is told why a sender was not recognised** (2026-12-22): exactly `airbnb-mail-intake.md` rule 38 with
    platform « Gîtes de France » and the dossier number in place of the confirmation code; the dashboard line
    (`IntakeAlert`) and the fiche banner render the server's `senderIssue`. Test:
    `client/src/plugins/gites-de-france-intake/__tests__/IntakeBanner.sender-issue.test.jsx`.
38. **The same nights sold again: only the latest dossier fills the fiche** (2026-12-29): exactly
    `airbnb-mail-intake.md` rule 39, with the gîte number and the dossier number. Test:
    `server/src/plugins/gites-de-france-intake/tests/rebooked-nights.unit.test.js` (2).

---

## 4. Architecture

The plugin system lives on the integration branch **`inte/plugins`** (phases 0 → P, not yet in
`master`). This feature targets that branch. Model plugin to copy: `weather-alerts` (one table, a
secret setting, a route, `ctx.data`, a settings section, tests).

### 4.2 The plugin — server (`server/src/plugins/gites-de-france-intake/`)

| File | T/C | Responsibility |
|---|---|---|
| `server/src/plugins/gites-de-france-intake/index.js` | C | `register(ctx)`: settings, the service wiring and `sdk.mailIntake.mount` (migrations, 15-min job, the `/api/gdf-intake` router, attention, data). |
| `server/src/plugins/gites-de-france-intake/mailParser.js` | C | Pure: mail text → structured booking or typed parse error (rules 4–6). |
| `server/src/plugins/gites-de-france-intake/rentFromNet.js` | C | Pure: `(net, ratePercent)` → candidate gross rents (rule 7). |
| `server/src/plugins/gites-de-france-intake/intakesModel.js` | C | `sdk.mailIntake.intakesTable` bound to `gdf_intakes` with `needs_rent` as a waiting status (the CRUD lives in the SDK base). |
| `server/src/plugins/gites-de-france-intake/intakeService.js` | C | `classify` and the match → `ctx.core.reservations.update` or proposal step, handed to the SDK `readPass`; apply / ignore / choose-rent. |

### 4.3 The plugin — client (`client/src/plugins/gites-de-france-intake/`)

| File / slot | Responsibility |
|---|---|
| `client/src/plugins/gites-de-france-intake/IntakeBanner.jsx` → `reservation.banners` | Applied / proposal / rent choice / unknown supplements. |
| `client/src/plugins/gites-de-france-intake/IntakeAlert.jsx` → `dashboard.alerts` | One line per intake in error or unmatched > 24 h. |
| `client/src/plugins/gites-de-france-intake/SettingsSection.jsx` → `settings.integrations` | Enabled, frequency (1–24 h), « Relever maintenant », sender address, IMAP host/port (pre-filled from the SMTP host), property → gîte-number map, « Tester la connexion ». |

**Component reuse:** MUI `Alert` / `Card` like the other plugin sections (`SettingsWeatherSection`, `LinenShortageAlert`). The banner stays
plugin-local; if a second intake plugin appears, it moves to `client/src/components/` then.

### 4.4 API contract (plugin routes, behind auth, 404 `PLUGIN_INACTIVE` when the plugin is not live)

| Method | Endpoint | Body | Response |
|---|---|---|---|
| GET | `/api/gdf-intake/reservation/:reservationId` | — | `{ intake: { id, status, error, receivedAt, receivedLabel, dossierNumber, netRent, rentCandidates: [{ rent, commission }], customLines: [{ label, amount }], iteaUrl } \| null }` — the banner, ready to render |
| POST | `/api/gdf-intake/:intakeId/apply` | `{ rent? }` | `{ status }` (`rent` chooses between two candidates; without one, a written intake answers its status and writes nothing, rule 12; « Saisie ignorée » when dismissed; 400 + `{ error }` on refusal) |
| POST | `/api/gdf-intake/:intakeId/dismiss` | — | `{ ok }` |
| GET | `/api/gdf-intake` | — | `{ items }` — intakes in error, or pending > 24 h (dashboard) |
| POST | `/api/gdf-intake/run` | — | `{ read, applied?, needs_rent?, proposed?, pending?, error?, ignored? }` or `{ skipped }` (« Relever maintenant ») |
| POST | `/api/gdf-intake/test-mailbox` | — | `{ ok, error? }`, never echoes the password |
| GET | `/api/gdf-intake/mailbox` | — | `{ host, port, user, hasPassword, lastRunAt }` |

---

## 5. Data model

Plugin table, created by `ctx.migrations` at install (never on a base without the plugin), declared
in `ctx.data` so the Plugins page can show and erase it:

```sql
CREATE TABLE IF NOT EXISTS gdf_intakes (
  id INTEGER PRIMARY KEY,
  messageId TEXT NOT NULL UNIQUE,
  receivedAt TEXT NOT NULL,
  dossierNumber TEXT,
  parsed TEXT,                 -- JSON of rule 4 fields
  status TEXT NOT NULL,        -- pending | applied | proposed | needs_rent | ignored | error
  error TEXT,
  reservationId INTEGER,
  appliedAt TEXT,
  dismissedAt TEXT,            -- the banner was closed
  createdAt TEXT DEFAULT CURRENT_TIMESTAMP
);
```

Plugin settings (`ctx.settings.declare`): `senderAddress` (default `resa@gdf07.com`), `imapHost`,
`imapPort` (993), `giteNumbers` (JSON `{ propertyId: "309700" }`, validated), `autoApply` (`1`), `lastRunAt`. No secret of
its own: the password is the SMTP one, read through `ctx.core.settings.mailbox()`. **No core column,
no core table.** `platforms.commissionPercent` is read, never written. **Operator action before use:**
the dev copy of 2026-10-08 holds `GitesDeFrance` at 0 % — set 10 % in Comptabilité › plateformes, keeping
in mind that the same % grosses up the Gîtes de France column of the tariff grid.

## 6. UI / UX

Decision page: `docs/specs/2026-10-15-gites-de-france-mail-intake.html`. Shipped copy (short, impersonal):

- Applied (green, closable): « Rempli depuis le mail Gîtes de France du 14/10 à 18:32. » + « Ajouté tel quel :
  « Panier petit-déjeuner » 24 € » when rule 13 applies.
- Rent choice (amber): title « Prix de location : 504,00 € ou 505,00 € ? », « Le mail ne donne que le net
  (454,00 €). Le reste de la fiche est rempli. », one button per rent with « commission 50,00 € » under it,
  link « Voir le dossier sur ITEA ».
- Proposal (blue): « Le mail Gîtes de France du … (dossier 11773) concerne cette fiche, déjà modifiée à la
  main. » [Appliquer] [Ignorer].
- Error (red, closable): « Le mail Gîtes de France du … n’a pas pu être appliqué : <raison> ».
- Dashboard: « Mails Gîtes de France à vérifier », one line per intake, « Ouvrir la fiche ».
- Settings card « Saisie Gîtes de France » in Paramètres › Intégrations: sender, frequency, IMAP server
  (« Vide : le serveur d’envoi (…) »), port, « N° de gîte de chaque logement », « Remplir seul une fiche
  iCal encore intacte », « Tester la connexion », « Relever maintenant », last pass.

Responsive: on `xs` the rent buttons stack full width and every button keeps 44 px; verified at 390 px
(no horizontal scroll). The settings rows stack on `xs`.

## 7. Test plan

- [x] `server/src/plugins/gites-de-france-intake/tests/reapply-real-core.unit.test.js` (6): rule 12, reading of
  2026-11-03: a POST without a rent writes nothing on `applied` or `needs_rent`, typed values stay, the rent choice moves
  the payment block only, dismissed refused, `error` retried.
- [x] `server/src/plugins/gites-de-france-intake/tests/mailParser.unit.test.js` (11): the 11773 layout
  with a fictitious guest (public repository), flattened HTML, towels + compound names + thousands, no
  supplement, both consistency refusals, other mails, phone forms, the 6 measured dossiers, 504/505
  ambiguity, no rate.
- [x] `.../tests/intakeService.unit.test.js` (18): sender/mailbox, auto-fill patch, payment block,
  rent choice, proposal, auto-apply off, pending → applied, unmapped gîte (pending, rule 18), no mapping → no read,
  `Message-ID` and dossier dedup, unreadable vs other mails, rate 0, custom lines, refused save, no
  e-mail, dismiss, no mailbox.
- [x] `.../tests/unmapped-gite-pending.unit.test.js` (2, audit 2026-10-27): rule 18 — unmapped → pending
  with its reason → applied once mapped; mapped without a fiche → pending, reason cleared.
- [x] Client `IntakeAlert.unmapped-gite.test.jsx` (1, audit 2026-10-27): the dashboard line of rule 18 says
  the server's reason.
- [x] `.../tests/isolation.unit.test.js` (1): rule 0 — no core file names the plugin's table, routes or
  folder outside the two registration lists.
- [x] Guards updated: catalogue count (13), module lists, job intervals (`plugins-phase-0`,
  `plugins-phase-1-sdk`, client `registry.test.jsx`), E2E `plugins-page.spec.js` (Installés (13)).
- [x] Client `IntakeBanner.rent.test.jsx` (1) and `IntakeBanner.states.test.jsx` (4).
- [x] Suites on 2026-10-15: server 4945 ✓, client 1538 ✓, E2E 98 ✓ (+1 skipped),
  `check-spec-coverage` 0 missing.
- [x] Manual, real browser on a copy of the dev base (IMAP stubbed with the fixture mail): settings card →
  gîte 309700 → « Relever maintenant » → the real iCal fiche 22296 (13–15/11) filled: Claire Dupont,
  n° 11773, 8/0/2/2, 4 doubles + 2 simples + 2 lits bébé, ménage 80 € not in complement; banner « 504 ou
  505 » → 504 → brut 603,20, taxe 19,20, commission 50, virement 534, final 594 — **identical to the
  manual entry of prod fiche 22308 that morning**. Mobile 390 px: no horizontal scroll. Plugin
  deactivated: route 404, no banner, no settings card. A second GdF fiche on the same dates (test clone)
  → error « Plusieurs fiches », nothing written.
- [x] 2026-12-22 rule 37: wording and storage covered by `server/src/tests/mail-sender-issue.unit.test.js` (8, shared with `airbnb-mail-intake.md` rule 38); client `IntakeBanner.sender-issue.test.jsx` (1); `IntakeBanner.sender-verification` back to 1 test.; `server/src/plugins/gites-de-france-intake/tests/sender-issue-wiring.unit.test.js` (2)
- [x] 2026-12-29 rule 38: `server/src/plugins/gites-de-france-intake/tests/rebooked-nights.unit.test.js` (2).

## 8. Out of scope

- Reading the ITEA portal (option B) — no ITEA credentials stored.
- Cancellation / modification mails.
- Postal address (not in the mail; not needed for the stay).
- Repairing the past fiches (operator decision 2026-10-15).
- Other platforms' mails (a sibling plugin would reuse the §4.1 SDK pieces).
- Merging `inte/plugins` into `master` (separate track).

## 9. Open questions

1. **IMAP host/port**: derived from the SMTP host by default, editable in the plugin settings —
   confirm on the first « Tester la connexion ». *Amended 2026-10-25 (specs/platforms/airbnb-mail-intake.md rule 4):*
   the default was the SMTP host itself (`smtp.gmail.com`), on which no IMAP pass can connect; it is now
   deduced as `imap.<domain>`. The reader moved to the SDK (`sdk.mailbox.readMailsFrom`), shared with the
   Airbnb intake plugin.

**Resolved (2026-10-15, operator):**

- ~~Frequency~~ → every 3 hours by default, no trigger on iCal imports; **superseded 2026-12-30** by `specs/platforms/mail-intake-on-ical-arrival.md`: the iCal import triggers the reading, no timer.
- ~~Banner placement~~ → new generic slot `reservation.banners` at the top of the fiche.

- ~~Sender address~~ → `resa@gdf07.com`.
- ~~IMAP account~~ → the same mailbox and credentials as the current SMTP.
- ~~Core or plugin?~~ → **plugin** `gites-de-france-intake`, not in the base installation; the core
  only gains the generic SDK pieces of §4.1.

- ~~Option A alone, or A + B?~~ → **A alone** (the booking mail). No ITEA credentials stored; the
  `/platform-booking-intake` skill stays the fallback.
- ~~Auto-apply or always propose?~~ → **auto-apply on an untouched iCal placeholder only**, proposal
  otherwise (rules 10–11).
- ~~Commission rate: setting or constant?~~ → **setting**: the existing `platforms.commissionPercent`
  (rule 7). The 2027 rate stays 10 % only if the membership was renewed before 30/09/2026.

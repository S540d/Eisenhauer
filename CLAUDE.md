# Eisenhauer Matrix – Claude Memory

## Projekt-Überblick

Progressive Web App (PWA) zur Aufgabenverwaltung nach der Eisenhauer-Matrix. Zusätzlich eine Android-App als Trusted Web Activity (TWA), die die PWA einbettet.

- **PWA:** https://s540d.github.io/Eisenhauer/
- **Android-App:** `Android/` – TWA via `com.google.androidbrowserhelper`

## Branch-Strategie

```
feature/issue-XXX → testing → main (production)
```

`staging` wurde entfernt (2026-06-03, Issue #7).

- PRs für Fixes/Features immer gegen **`testing`** anlegen
- `gh pr merge <nr> --squash --delete-branch` für Feature→testing
- `gh pr merge <nr> --squash` für testing→main (kein `--delete-branch`!)
- **Vor Push:** lokale Tests (`npm test`); kein Merge bei CI-Fail
- `main` ist protected

### CI-Gate: PRs gegen `testing` laufen praktisch ohne CI (#381)

Seit PR #381 triggern `ci-cd.yml` und `standards-audit.yml` nur noch bei `pull_request` gegen **`main`**. Auf einem PR Feature→`testing` läuft daher nur `mergeability` (plus CodeQL/Security-Scans) – **keine Unit-Tests, kein Lint, kein Build, kein E2E**. Der `push`-Trigger auf `testing` greift erst *nach* dem Merge.

Praktische Konsequenzen:

- **`npm test` und `npm run lint` lokal ausführen ist nicht optional**, sondern der einzige Gate vor `testing`. Grünes CI auf einem Feature-PR sagt nichts über die Tests aus.
- Das erste echte CI-Gate ist der Release-PR `testing` → `main`. Regressionen fallen dort gebündelt auf, nicht mehr am einzelnen Feature-PR.
- Beim Bewerten eines gemergten PRs nie aus „CI war grün" auf „Tests liefen" schließen – erst prüfen, *welche* Checks überhaupt getriggert wurden.

## Android-App (TWA)

- Package: `com.sven4321.eisenhauer`
- `MainActivity` extends `LauncherActivity` (androidbrowserhelper)
- Konfiguration hauptsächlich über Metadaten in `AndroidManifest.xml`

### Farben (`colors.xml` auf `testing`/aktuellem Stand)

Alle Farben sind `#000000` um das PWA-`manifest.json`-Theme zu spiegeln:
- `statusBarColor`
- `navigationBarColor`

### Splash-Screen (Issue #241, PR #258, gemerged)

Der alte TWA-Splash-Screen (Gradient-Drawable `splash_background.xml` mit Icon in einer Box) wurde entfernt. Es werden keine TWA-seitigen Splash-Screen-Metadaten mehr gesetzt:
- `SPLASH_IMAGE_DRAWABLE` → entfernt
- `SPLASH_SCREEN_BACKGROUND_COLOR` → entfernt
- `SPLASH_SCREEN_FADE_OUT_DURATION` → entfernt

Beim App-Start wird jetzt ausschließlich der moderne PWA-Splash-Screen angezeigt.

### Debug- und Release-Build nicht gleichzeitig installierbar (Issue #516, offen)

Die FileProvider-Authority steht in `AndroidManifest.xml` fest auf `com.sven4321.eisenhauer.fileprovider` statt `${applicationId}.fileprovider`. Liegt eine Debug-/Staging-/Beta-Variante auf dem Gerät, scheitert die Installation der Release-Variante mit `INSTALL_FAILED_CONFLICTING_PROVIDER`. Bis zum Fix für den Gerätetest die andere Variante deinstallieren (löscht deren lokale Daten, vorher fragen).

### Edge-to-Edge / Android 15 API-Deprecations (Issue #368, PR #374, gemerged)

`androidbrowserhelper` 2.5.0 → 2.7.2 angehoben, behebt Play-Console-Meldung zu deprecated Edge-to-Edge-APIs in der TWA-Library; kein eigener App-Code betroffen. Details: [`docs/INCIDENTS.md`](docs/INCIDENTS.md#edge-to-edge--android-15-api-deprecations-issue-368-pr-374-gemerged).

### R8/ProGuard-Optimierung (Issue #367, PR #375, gemerged – am Gerät verifiziert)

Blanket `-keep class androidx.** { *; }` aus `proguard-rules.pro` entfernt (machte R8-Shrinking wirkungslos). **Am 2026-12-17 mit v1.12.6/vc31 am Gerät verifiziert** (Universal-APK aus dem signierten Release-AAB, Nexus 6 / Android 7.1). Nach jeder Änderung an `proguard-rules.pro` oder einem Library-Upgrade wieder so testen: `bundletool build-apks --mode=universal` aus dem Release-AAB, per `adb install` aufs Gerät. Details: [`docs/INCIDENTS.md`](docs/INCIDENTS.md#r8proguard-optimierung-greift-nicht-issue-367-pr-375-gemerged--verifikation-offen).

### App-Start-Crash: ManageDataLauncherActivity fehlte im Manifest (Issue #434, PR #435/#436, gemerged, Release v1.12.5/vc30)

Ein androidbrowserhelper-Upgrade kann neue **Manifest-Pflichteinträge** einführen, die weder Compile- noch CI-Fehler erzeugen, sondern nur zur Laufzeit crashen (hier: `ManageDataLauncherActivity` fehlte). Nach jedem `androidbrowserhelper`-Versionssprung die Release-Notes auf neue Pflicht-Manifest-Einträge prüfen. Details: [`docs/INCIDENTS.md`](docs/INCIDENTS.md#app-start-crash-managedatalauncheractivity-fehlte-im-manifest-issue-434-pr-435436-gemerged-release-v1125vc30).

## Features

### Sentry Error Monitoring (Issue #263)

`initSentry()` in `js/modules/sentry.js`, aufgerufen als erstes in `initApp()` (script.js).

- Nur in **production** aktiv (`CURRENT_ENV === 'production'` + `VITE_SENTRY_DSN` gesetzt)
- Setzt `window.errorTracker` → klinkt sich in `ErrorHandler._trackError()` ein
- **Benötigte Secrets (GitHub Actions, production environment):**
  - `VITE_SENTRY_DSN` — DSN aus Sentry-Projekt-Settings
  - `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT` — für Source-Map-Upload (optional)

### Firebase Analytics (Issue #318)

`logAppOpen()` wird in `initApp()` (script.js) aufgerufen und ist in `js/modules/firebase-init.js` implementiert.

- Nur in **production** aktiv (`CURRENT_ENV === 'production'` + `measurementId` gesetzt)
- Erkennt PWA vs. Browser via `window.matchMedia('(display-mode: standalone)')`
- Loggt Event `app_open` mit Parameter `app_mode: 'standalone' | 'browser'`
- Metriken einsehbar im **Firebase Console → Analytics → Events** (DAU/WAU/MAU unter „Active users")
- Voraussetzung: `VITE_FIREBASE_MEASUREMENT_ID` muss als GitHub Actions Secret gesetzt sein (production environment)

### Cloud-Backup: auf Firestore migriert (Issue #396, #359 – Option 1)

Cloud-Backup liegt seit Issue #396 in **Firestore** (`users/{userId}/backups/{backupId}`), nicht mehr in Firebase **Storage**. Storage verlangt seit Oktober 2024 den kostenpflichtigen **Blaze-Tarif**, das Projekt läuft auf **Spark** (#254) – deshalb schlug dort *jeder* Upload fehl. Firestore bleibt auf Spark kostenlos.

**Maßgebliche Doku: [`docs/DATENSICHERUNG.md`](docs/DATENSICHERUNG.md)** (Konzept, Datenmodell, Sicherheitsaudit, Migrationsplan, Runbook).

- Das Backup-Dokument speichert den Task-Baum als **JSON-String im Feld `payload`** (nicht als verschachtelte Map) – Dokument bleibt flach, Rules brauchen das Task-Schema nicht zu kennen.
- **Grössenlimit:** `uploadBackup()` bricht ab 800 KiB ab (Firestore-Hardlimit ist 1 MiB; der Puffer deckt Firestore-Overhead ab).
- **Zeitstempel:** `normalizeTask()` normalisiert `createdAt`/`completedAt` auf Epoch-Millisekunden. Ein Firestore-`Timestamp` überlebt `JSON.stringify` nicht und würde den numerischen Vergleich in `getVisibleTasks` brechen.
- **Restore existiert jetzt:** vorher waren `restoreBackup()`/`downloadBackup()` exportiert, aber **nirgends aufgerufen** – es gab keine UI. Jetzt: Einstellungen → Cloud Backup → „Wiederherstellen".
- Restore nutzt `replaceAllTasksInFirestore()` (storage.js), **nicht** `saveAllTasksToFirestore()` – letzteres löscht keine entfernten Tasks, der Backup-Stand würde also nicht reproduziert. Bewusst **ohne** Offline-Queue: ein halb angewendeter Restore würde Daten vernichten.
- Vor jedem Restore wird automatisch ein **Sicherungs-Backup** des aktuellen Standes angelegt; scheitert das, bricht der Restore ab. Das Backup wird **vor** dem Snapshot geladen, sonst könnte die Rotation (`MAX_BACKUPS = 4`) genau das gewählte Backup löschen.
- **Firebase Storage ist vollständig entfernt** (`getStorage()`-Init, SDK-Import, CSP-Origins). Nicht wieder einführen, solange das Projekt auf Spark läuft.
- **Alte Storage-Backups** (vor dem Spark-Downgrade) sind auf Spark nicht lesbar und wurden **nicht** migriert – siehe `docs/DATENSICHERUNG.md`, Abschnitt 5.

### Firestore Security Rules: jetzt versioniert (Issue #396)

Deploy über `npm run rules:deploy`, Konfiguration in `firebase.json`. **`hasOnlyAllowedFields()` ist bewusst eine Obermenge** aller je geschriebenen Felder (Service-Worker-Cache → ältere Clients müssen weiterlaufen): neue optionale Task-Felder erst dort deployen, **dann** den schreibenden Client ausliefern, sonst lehnen die Rules den Write ab. Seit 2026-08-27 deployt (Rollout #404) in `eisenhauer-matrix` **und** `eisenhauer-testing`, Rollback-Pfad unter `docs/rules-backup/firestore.rules.pre-404`. `docs/FIREBASE_SECURITY_RULES.md` ist in Teilen überholt. **Testing hat kein Firebase mehr** (#406): Build mit `VITE_DISABLE_CLOUD=true`, nur Gastmodus, Firebase-Secrets nur im Produktions-Build (`deploy-unified.yml`); Rules-Prüfung über Rules Playground, siehe `docs/DATENSICHERUNG.md` Abschnitt 5.

Der Rollout #404 war tatsächlich eine **Verschärfung** (vorher fehlte Feldvalidierung UND der `match`-Block für `backups` komplett, wodurch jeder Backup-Write durchs abschliessende Deny fiel) – vor jeder künftigen Regelverschärfung dieselbe Prüfung fahren. Details: [`docs/INCIDENTS.md`](docs/INCIDENTS.md#firestore-regeln-deploy-404-war-eine-verschärfung-keine-harmlose-erweiterung-issue-396-406408409).

### Export CSV & Markdown (Issue #179, PR #332)

Export-Buttons in den Einstellungen unter „Daten" (kein Feature-Flag):

- `js/modules/export.js` – `exportCsv(tasks, lang)` und `exportMarkdown(tasks, lang)`
- CSV: alle Felder (ID, Text, Quadrant, Kategorie, erstellt, fällig, abgeschlossen)
- Markdown: nach Quadrant gruppiert, mit Checkboxen
- Labels und Datumsformat folgen der aktuellen App-Sprache (de/en)
- i18n: `settings.exportCsvBtn` / `settings.exportMarkdownBtn` in `translations.js`

### Smart Suggest – Quadrant-Vorschlag (Issue #179, PR #332)

Echtzeit-Keyword-Analyse im Quick-Add-Dialog, hinter **Smart Features**-Flag:

- `js/modules/smart-suggest.js` – `suggestSegment(text)` gibt Segment-ID 1–4 oder `null` zurück
- Listener auf `#quickAddInput` in `setupEventListeners()` in `script.js`
- Hinweis-Element `#smartSuggestHint` / `#smartSuggestText` in `index.html`
- Flag-Check: `localStorage.getItem('smartFunctionsEnabled') === 'true'`
- i18n: `smartSuggest.prefix` in `translations.js`; Labels in `SEGMENT_SUGGEST_LABELS` im Modul

### Matrix-Verteilung in den Metriken (Issue #179, PR #332)

Balkendiagramm im Metriken-Dialog, hinter **Smart Features**-Flag:

- `renderMatrixStats(allTasks, lang)` in `script.js` – rendert CSS-Balken ohne externe Library
- Abschnitt `#matrixStatsSection` / `#matrixStatsBars` in `index.html`; nur sichtbar wenn Smart Features aktiv
- CSS-Klassen in `style.css`: `.matrix-stats-bars`, `.matrix-stats-row`, `.matrix-stats-bar-wrap`, `.matrix-stats-bar`
- i18n: `metrics.matrixStats` in `translations.js`

### Quick-Add-Modal: kompaktes Layout (PR #346)

Das „Neue Aufgabe"-Fenster (`#quickAddModal` in `index.html`, geöffnet via `openQuickAddModal()` in `js/modules/ui.js`) wurde verschlankt, weil selten genutzte Optionen zu viel Platz beanspruchten:

- **Wiederholung** (`#quickRecurringEnabled`) und **Fälligkeit** (`#quickDueDateEnabled`) sind jetzt Checkbox+Icon-Buttons (`.icon-toggle`, `#quickRecurringToggle` / `#quickDueDateToggle`) im selben cleanen SVG-Stil wie der Fokus-Modus-Toggle (`#focusModeToggle`, Feather-Icons mit `stroke="currentColor"`, Rahmen aus `--card-bg`/`--grid-color`). Aktiv-Zustand: Klasse `icon-toggle-checked`, Akzentfarbe `#667eea` + Glow (Listener in `script.js`, `setupEventListeners()`).
- Checkbox-Fälligkeit blendet `#quickAddDueDate` ein und ruft `showPicker()` auf, um den nativen Kalender direkt zu öffnen.
- **Abbrechen**-Button entfernt (Schließen weiterhin per Klick außerhalb des Modals).
- **Hinzufügen**-Button entfernt; stattdessen ein **OK**-Button (`#quickAddSubmitBtn`, Text aus `lang.buttons.ok`) direkt neben dem Eingabefeld (`.quick-add-input-row`).
- Neuer i18n-Key `buttons.ok` (de/en) in `translations.js`.

### Kategorien / Kalender-Umschalter (Issue #198 + #259, PR #260)

Aufgaben haben ein optionales Feld `task.category` mit den Werten `'private'` oder `'business'` (siehe `filterByCategory` in `js/modules/tasks.js`). Aufgaben ohne Kategorie werden beim Filtern wie `'private'` behandelt.

- **#198:** Kategorisierung eingeführt (Datenmodell, Filter, Quick-Add-Auswahl), aber hinter einem Settings-Schalter versteckt.
- **#259/#260:** Sichtbarer, segmentierter **Umschalter** im Header (`#categorySwitcher`, Buttons `Alle / Privat / Beruflich`). Persistiert in `localStorage` unter `categoryFilter` (`''` = Alle). Filtert beim Render und der Quick-Add-Dialog wählt die aktive Kategorie vor (pro Aufgabe überschreibbar, inkl. „Keine"). Es gibt **keinen** separaten Auto-Assign-Schalter mehr – die sichtbare Quick-Add-Vorauswahl ist die einzige Quelle der Wahrheit (alle Adds laufen über das Modal).
- i18n: `categoryFilter.{switcherLabel,all,private,business,...}` in `js/modules/translations.js`; `updateLanguageUI` aktualisiert Button-Texte **und** das barrierefreie `aria-label` des Switchers.

### Design-Tokens, Onboarding & Micro-Interactions (Issue #352 B1–B3)

**B1 – Design-Tokens konsolidieren:** Die zuvor toten CSS-Variablen `--primary-color`, `--primary`, `--primary-rgb` und `--hover-bg` sind jetzt in `:root` (und im `prefers-color-scheme: dark`-Block für `--hover-bg`) echt definiert (`#667eea` / `102, 126, 234`). Alle Literal-Hex-Vorkommen von `#667eea` in `style.css` (außer der Segment-Farbmap in `script.js`, die eine andere Bedeutung hat) wurden durch `var(--primary-color)` ersetzt.

**B2 – Onboarding & Empty States:** Neues Modul `js/modules/onboarding.js`. Solange eine Aufgaben-Matrix komplett leer ist (kein Task je hinzugefügt) und Onboarding nicht dismissed wurde, zeigt `renderSegment()` in `js/modules/ui.js` pro leerem Segment 1–4 einen dismissable Demo-Task samt kurzer Quadranten-Erklärung (`translations.js` → `onboarding.{demoTasks,explanations,demoBadge,dismissLabel}`). Nach dem ersten echten `handleAddTask()`-Aufruf (script.js) wird Onboarding dauerhaft über `dismissOnboarding()` beendet (localStorage `onboardingDismissed`), damit es nicht wiederkehrt, wenn die Matrix später erneut leer wird. Einzelne Demo-Tasks lassen sich per ✕ ausblenden (`dismissSegmentDemo()`, localStorage `onboardingDemoDismissed`); sind alle vier dismissed, gilt Onboarding ebenfalls als beendet. Danach (und für Segment 5 „Fertig!") zeigt jedes leere Segment eine freundliche Empty-State-Message (`translations.js` → `emptyState.{1-5}`).

**B3 – Micro-Interactions & Motion:** „Erledigt"-Häkchen lösen eine kurze Puls-/Glow-Animation aus (`createTaskElement()` in `ui.js` fügt `task-completing` hinzu, `callbacks.onToggle` wird erst nach ~220ms aufgerufen; bei `prefers-reduced-motion: reduce` sofort ohne Delay). Drag & Drop dimmt jetzt alle Nicht-Ziel-Quadranten (`body.is-dragging .segment:not(.drag-target-segment)`) sowohl im Touch-Pfad (`DragManager#activateDragMode`/`#detectDropTarget`) als auch im Desktop-HTML5-DnD-Pfad (`#handleDragStart`/`#handleDragEnd`/`setupDropZone()` in `drag-manager.js`). Alle neuen Animationen sind im bestehenden `@media (prefers-reduced-motion: reduce)`-Block am Ende von `style.css` deaktiviert.

### Performance: `saveAllTasks()` per Firestore-Batch (Issue #337)

`saveAllTasks()` in `script.js` (genutzt bei Reorder und Import) schrieb für angemeldete Nutzer bisher jede Aufgabe einzeln sequentiell mit `await saveTaskToFirestore(...)` – bei vielen Aufgaben spürbar blockierend.

- Neue Funktion `saveAllTasksToFirestore(tasksBySegment, userId, db)` in `js/modules/storage.js` – schreibt alle Tasks über `writeBatch`, in Chunks à max. 500 Operationen (Firestore-Batch-Limit), analog zum bestehenden Muster in `importGuestTasksToFirestore`.
- `saveAllTasks()` ruft jetzt `saveAllTasksToFirestore()` statt der Einzel-Write-Schleife auf.
- **Bestehende Exports bleiben unverändert importierbar:** `saveTaskToFirestore`, `updateTaskInFirestore`, `deleteTaskFromFirestore` und alle anderen Storage-Exports wurden nicht entfernt oder umbenannt – einzelne Task-Operationen (Add/Update/Delete) laufen weiterhin über diese Funktionen inkl. Offline-Queue/Retry-Logik. `saveAllTasksToFirestore` ist ein rein additiver neuer Export.
- Gast-Modus (`saveGuestTasks`) unverändert.

### Bestehende Aufgaben bearbeiten (PR #378)

Klick auf den Task-Text öffnet das bestehende Quick-Add-Modal (`openQuickAddModal()` in `js/modules/ui.js`) wieder – vorausgefüllt statt leer – und speichert Änderungen per `updateTask()` (`js/modules/tasks.js`) statt eine neue Aufgabe anzulegen. Kein separates Edit-Modal.

- `openQuickAddModal(segmentId, onAddTask, translations, currentLanguage, existingTask = null)` – neuer optionaler 5. Parameter `existingTask`. Ist er gesetzt: Text/Fälligkeit/Wiederholung/Kategorie/Notiz werden vorausgefüllt, Titel wird zu `lang.quickAddModal.editTitle` ("Aufgabe bearbeiten"/"Edit Task"), der Submit-Button zu `lang.buttons.save` ("Speichern"/"Save") statt `lang.buttons.ok`.
- **Callback-Signatur erweitert:** `onAddTask(text, segmentId, recurring, dueDate, category, notes, taskId)` – `taskId` ist der neue, angehängte 7. Parameter (`existingTask?.id ?? null`), analog zu `notes` (Issue #371/PR #372, gemergt kurz vor #378 – deshalb Merge-Konflikt in `ui.js` beim Zusammenführen der beiden Feature-Branches, siehe unten). Bestehende Aufrufer, die `onAddTask` mit der alten (kürzeren) Signatur implementieren, funktionieren unverändert weiter – der zusätzliche Parameter wird einfach ignoriert, wenn nicht referenziert.
- `createTaskElement()` in `ui.js`: Klick auf `.task-content` (nicht auf Checkbox/Wiederholungs-Icon/Notiz-Icon/Löschen-Button – die stoppen weiterhin `event.propagation`) ruft `callbacks.onEditTask(task)`. Neue CSS-Klasse `.task-content-editable` (`cursor: pointer`) als visueller Hinweis.
- `script.js`: `handleEditTask(taskText, segment, recurringConfig, dueDate, category, notes, taskId)` ruft `updateTask()` auf und speichert je nach Modus (Firestore/`saveGuestTasks`); `handleOpenEditTask(task)` öffnet das Modal im Edit-Modus; beide über `onEditTask: handleOpenEditTask` in `renderTasksWithCallbacks()` verdrahtet.
- **Kein Segment-Wechsel im Edit-Modus** – das Modal hat keinen Segment-Picker, Editieren ändert nur Text/Fälligkeit/Wiederholung/Kategorie/Notiz im selben Quadranten.
- i18n: neue Keys `buttons.save` und `quickAddModal.editTitle` in `translations.js` (de/en).

### Optionale Task-Felder löschen: `deleteField()` statt Feld weglassen

`updateTaskInFirestore()` schreibt mit `setDoc(..., { merge: true })` – ein **weggelassenes** Feld heißt dort „alten Wert behalten", nicht „löschen". Optionale Felder (`completedAt`, `recurring`, `dueDate`, `category`, `notes`), die der Nutzer leeren kann, müssen den leeren Fall deshalb immer explizit als `deleteField()` senden:

```js
updateData.dueDate = task.dueDate ? task.dueDate : deleteField();
```

Regression-Tests in `tests/unit/storage.test.js` (`describe('updateTaskInFirestore clearable fields')`) – laufen nur lokal über `npm test` (CI-`--exclude`). Details/Fund-Historie: [`docs/INCIDENTS.md`](docs/INCIDENTS.md#optionale-task-felder-blieben-nach-dem-leeren-in-firestore-stehen-pr-383-gefunden-beim-review-von-pr-382).

### Blockierte Major-Dependency-Bumps (Stand 2026-09-07)

Vier Dependabot-PRs bleiben absichtlich offen, weil ihr `CI/CD - Automated Quality Checks`-Job real fehlschlägt (nicht CI-Flake, per Job-Log verifiziert):

- **#427 – TypeScript 5.9.3 → 7.0.2:** `npm ci` bricht mit `ERESOLVE` ab. `@typescript-eslint/eslint-plugin@8.68.0` verlangt Peer `typescript@">=4.8.4 <6.1.0"` – TS7 (der neue Go-basierte Compiler, überspringt sogar Major 6) wird vom aktuell installierten `@typescript-eslint` schlicht nicht unterstützt. Kein Fix im Repo möglich, bis `@typescript-eslint/*` ein TS7-kompatibles Release bringt. Nichts tun, PR offen lassen.
- **#426 – Vite 7.3.6 → 8.2.2:** `npm ci` läuft durch, aber `npm run build` bricht mit `TypeError: manualChunks is not a function` ab. Vite 8 nutzt den Rolldown-Bundler, der für `manualChunks` in `vite.config.js` nur noch eine **Funktion** akzeptiert, kein Objekt mehr. Real behebbar, aber erfordert eine Code-Änderung an `vite.config.js` über den reinen Dependency-Bump hinaus – bewusst nicht ungefragt umgesetzt.
- **#449/#450 – @vitest/ui bzw. vitest 4.1.11 → 5.0.0:** gleicher Root Cause, daher als ein Punkt geführt. `npm ci` bricht mit `ERESOLVE` ab: Dependabot bumpt jeweils nur ein Vitest-Teilpaket, `@vitest/coverage-v8` bleibt auf `^4.1.11` stehen und verlangt Peer `vitest@4.1.11` – Konflikt mit dem gleichzeitig geforderten `vitest@^5.0.0`. Selbst nach einem synchronen Bump aller `@vitest/*`-Pakete auf 5.0.0 wäre als nächstes Hindernis Node im Weg: vitest 5 verlangt `^22.12.0 || ^24.0.0 || >=26.0.0`, das Repo lief damals laut `.nvmrc` auf Node 20 (seit #502/#496 Node 26, diese Hürde ist weg). Ein probeweiser vollständiger Bump aller drei Pakete auf 5.0.1 zeigt zusätzlich, dass `tests/setup.js` bricht (`global.localStorage = ...` schlägt fehl, weil happy-doms Vitest-5-Integration `window.localStorage` nur noch als Getter bereitstellt). Kein Fix im Rahmen eines reinen Dependency-Bumps – erfordert einen bewusst geplanten Node-Versions-Wechsel (CI-Runner, Android-Toolchain-Kompatibilität prüfen), einen zusammengefassten `@vitest/*`-Group-Bump und eine Anpassung von `tests/setup.js`. Beide PRs offen lassen, bis das angegangen wird.
  - **#449 wurde am 2026-09-07 trotzdem direkt auf `main` gemergt** (Verstoß gegen „Merge auf main nur mit expliziter schriftlicher Freigabe" – vermutlich versehentlich als Teil des Batches #445–#450 durchgerutscht, da es strukturell wie die unkritischen CI-Bumps aussah). Bump nur des Teilpakets `@vitest/ui` auf 5.0.0, ohne `vitest`/`@vitest/coverage-v8` mitzuziehen → `npm ci` auf `main` seitdem kaputt (ERESOLVE), bis zum Fix in PR #461 (2026-09-20) unbemerkt, weil auf `main` selbst kein CI-Lauf mehr stattfand (kein Push, keine PRs direkt gegen `main` offen) und die Kollision erst beim nächsten Release-PR `testing`→`main` (#459) auffiel. Fix: `@vitest/ui` in PR #461 zurück auf `^4.1.11`. **Lehre:** Ein einzelnes Dependabot-Paket aus einer PR-Gruppe zu mergen, ohne die anderen PRs derselben Gruppe (hier #450, das `vitest`+`@vitest/coverage-v8` gemeinsam gebumpt hätte) zu prüfen, kann `npm ci` auf `main` lautlos brechen.

Alle vier PRs vor einem erneuten Dependency-Update-Lauf nicht blind mergen, nur weil `review-gate` grün ist – das prüft nur Merge-Konflikte, nicht den echten Build. Nach jedem Dependabot-Merge-Batch zusätzlich `npm ci` (nicht `npm install`) frisch (ohne bestehendes `node_modules`) gegen den neuen `main`-Stand verifizieren, gerade wenn nur ein Teil einer PR-Gruppe gemergt wird.

## Test-Coverage (Stand 2026-09-20)

Gemessen über die in `vitest.config.js` `coverage.include` gelisteten Module (aktuell 8: `store.js`, `notifications.js`, `error-handler.js`, `translations.js`, `tasks.js`, `version.js`, `undo.js`, `onboarding.js` – die letzten beiden seit PR #443/Issue #442 Punkt 1):

| Metrik | Wert |
|---|---|
| Statements | 89.84% |
| Branches | 80.11% |
| Functions | 98.05% |
| Lines | 89.72% |

- Schwellenwerte in `vitest.config.js`: alle auf **80%** gesetzt (schlägt fehl wenn darunter) – Branches liegt mit 80.11% weiterhin knapp am Limit, bei weiteren `coverage.include`-Erweiterungen zuerst lokal mit `npm run test:coverage` prüfen. **Vorfall 2026-09-20:** Die Aufnahme von `undo.js`/`onboarding.js` (PR #443) drückte Branches ohne Nachtest zunächst auf 79.68% und blockierte damit den Release-PR `testing`→`main` (#459) in CI. Fix in PR #460: gezielte Tests für die konkret fehlenden Branches (`clearUndoStack()`, Toast-Timer-Ersetzung in `undo.js`; Nicht-Array-JSON in `onboarding.js`) statt Produktionscode-Änderungen. **Merke:** Ein neues Modul ins `coverage.include` aufzunehmen ist erst mit vollständiger Branch-Abdeckung sicher – sonst reißt es die globale Schwelle erst beim nächsten Release-PR, nicht beim Feature-PR (siehe „CI-Gate" oben: Feature-PRs gegen `testing` laufen ja ohne Unit-Tests).
- **`coverage.include` ist eine echte Allowlist** – nur gelistete Module zählen für Statements/Branches/etc., der Rest (u.a. `ui.js`/`ui-render.js`/`ui-modals-*.js`, `storage.js`, `drag-*.js`, `auth.js`) ist komplett unvermessen, nicht nur „ausgeschlossen". Siehe Issue #442 Punkt 1: schrittweise um 1-2 gut getestete Module pro PR erweitern statt in einem Rewrite
- CI führt Tests mit `--exclude="tests/unit/storage.test.js"` aus (separates Problem: `storage.js` selbst ist ohnehin nicht in `coverage.include`)
- Coverage-Badge in `README.md` verlinkt auf `ci-cd.yml`

## Offene Issues (Backlog-Stand 2026-12-17)

Der Backlog wurde am 2026-07-29 von 19 auf 7 offene Issues konsolidiert. Am 2026-08-27 kamen aus dem Rollout #404 drei Befunde dazu (#406, #408, #409), #359 wurde geschlossen. #409 und #408 wurden per PR #411 auf `testing` gefixt und sind inzwischen (Release nach `main` erfolgt) auf GitHub geschlossen. Am 2026-09-03 wurde #428 (5 Dependabot-High-Severity-Alerts) durch reguläre Dependency-Bumps auf `main` geschlossen. Am 2026-09-04 wurde #296 wegen Sicherheitsbedenken geschlossen. Am 2026-09-05 kam #434 (App-Start-Crash) dazu und wurde noch am selben Tag per PR #435/#436 gefixt und mit Release v1.12.5/vc30 automatisch geschlossen (siehe Abschnitt „App-Start-Crash: ManageDataLauncherActivity" oben). Am 2026-09-06 wurde der erste wiederkehrende Code-Health-Audit als #442 angelegt und alle 7 Befunde noch am selben Tag per PR #443 auf `testing` umgesetzt und geschlossen (siehe „Kürzlich erledigt" unten).

| # | Titel | Prio |
|---|-------|------|
| #516 | **Android: FileProvider-Authority an `applicationId` koppeln** – Debug und Release nicht gleichzeitig installierbar, siehe Abschnitt im Android-Teil oben. Kann mit dem nächsten AAB mitgehen | Low |
| #493 | **Audit 2026-11:** Deploy-Trigger ohne Event-Check, Audit nicht blockierend, falscher Fingerprint in Doku | Medium |
| #352 | **Strategie/Epic: App aufwerten** – Dachplanung (Reflect/Focus/Capture), löst das alte Brainstorm #179 ab. B1–B3 erledigt, A1–A5/B4/B5/C offen | Medium |
| #324 | Sentry-Projekt anlegen + Secrets in GitHub Actions hinterlegen (reiner Ops-Task, Code ist fertig) | Medium |

> **Wichtig für künftige Backlog-Updates:** Diese Tabelle listete zuvor mehrere längst geschlossene Issues (#263, #265, #256, #245, und – bis zum 2026-08-28-Abgleich – #385, #348, #351, #266). Vor dem Ergänzen bitte gegen die tatsächlich offenen Issues auf GitHub abgleichen, nicht blind fortschreiben.

### Backlog-Konsolidierung 2026-07-29

Geschlossen und warum – damit nicht später erneut aufgemacht:

| # | Grund |
|---|-------|
| #369, #371 | bereits umgesetzt (PR #372 bzw. #373, beide auf `testing`), Issues nur nie geschlossen |
| #330 | bereits seit PR #360 auf `testing` umgesetzt |
| #337, #368 | umgesetzt in PR #374 |
| #179 | abgelöst durch #352 (sagt das im eigenen Body) |
| #355 | Duplikat von #359 (Symptom vs. Root Cause) |
| #254 | mit #359 zusammengeführt – gleiche Tarif-Entscheidung |
| #126 | wontfix, entsprechend der Empfehlung im Issue selbst („Do Nothing") |
| #55 | wontfix – GitHub-Pages-Pfade sind inhärent case-sensitive, ohne eigene Domain nicht lösbar |
| #36 | Gamification kollidiert mit der Anti-Bloat-Regel aus #352 |
| #19 | eigene Domain aktuell nicht geplant |

### Kürzlich erledigt

- **2026-12-17 – Release 1.12.6 / vc31 (#512, Release-PR #511):** Web und Android wieder auf derselben Version. `minSdk` 24 (die Play Console verlangt das für den automatischen Schutz). Node 26 über `.nvmrc` (#502, #496 geschlossen); ein Test-AAB dafür war nicht nötig, weil die TWA kein JavaScript im AAB enthält. R8-Gerätetest (#367) bestanden. Tag `v1.12.6`. Nachgezogen: `timeout-minutes: 15` für den E2E-Job (#515), nachdem er bei #511 20 Minuten in „Install Playwright Browsers" hing.

- **2026-11-03 – #406 Testing-Umgebung isoliert (PR #489, Release #486):** Die Testing-URL wird ohne Firebase gebaut (`VITE_DISABLE_CLOUD=true`) und startet direkt im Gastmodus. Damit kann sie keine Live-Daten mehr erreichen (betrifft auch die Android-Beta-App). Firebase-Secrets gibt es nur noch für den Produktions-Build, `rules:deploy:testing` ist entfernt. Im selben Release: #488 entfernt den `minimatch`-Override aus #484, der den Service-Worker-Precache leerte (3 statt 19 Einträge). PRs gegen `testing` bekommen keine CI, deshalb vor dem Merge lokal Build und Precache-Zahl prüfen.

- **2026-09-20 – Release-PR #459 (`testing`→`main`) freigeräumt:** Zwei Blocker gefunden und gefixt, siehe Abschnitte „Test-Coverage" und „Blockierte Major-Dependency-Bumps" oben für Details:
  - **PR #460:** Coverage-Branches-Schwelle (80%) durch neue, ungetestete Branches in `undo.js`/`onboarding.js` gerissen (79.68%) – gezielte Tests ergänzt, 80.11%.
  - **PR #461:** Danach noch ein echter Merge-Konflikt zwischen `testing` (entfernte `chart.js`, Issue #442) und direkt auf `main` gemergten Dependabot-Bumps (#448/#449) in `package.json`/`package-lock.json`. Dabei auch die Regression aus #449 gefixt (`@vitest/ui` allein auf 5.0.0 gebumpt, Rest der vitest-Familie auf 4.x – brach `npm ci` auf `main` seit 2026-09-07 unbemerkt).
  - #459 danach konfliktfrei, vom Nutzer gemergt.

- **#442** – Erster wiederkehrender Code-Health-Audit (Standard aus project-templates#136), alle 7 Befunde per PR #443 auf `testing` umgesetzt, jeder Punkt ein eigener Commit, keine Verhaltensänderung: `vite.config.js` bereinigt (entfernte `firebase/storage`-Referenz), toten Export `checkPersistentStorage` entfernt, unbenutzte `chart.js`-Abhängigkeit entfernt (Precache ~1082 KiB → ~880 KiB), `buildTaskData()`-Hilfsfunktion in `storage.js` extrahiert (löst die 4-fache Duplikation, die den `deleteField()`-Bug verursacht hatte), hartkodierte `#9ca3af`-Vorkommen in `style.css` auf `var(--text-light)` umgestellt, `vitest.config.js` coverage.include um `undo.js`/`onboarding.js` erweitert (siehe Abschnitt „Test-Coverage" oben). **Größter Einzelpunkt:** `js/modules/ui.js` (2026 Zeilen, God-Module) in vier Dateien aufgeteilt – `ui-render.js` (Task-Rendering), `ui-modals-task.js` (Quick-Add/Edit-Recurring/Tutorial-Modal), `ui-modals-settings.js` (Settings/About/Personalize/Metrics/Backup-Modal), `ui.js` selbst bleibt als schlanker Re-Export-Barrel (Online/Sync-Status, Sprachumschaltung) für Abwärtskompatibilität bestehen – bestehende Importe aus `'./ui.js'` (`script.js`, Tests) mussten nicht angepasst werden. **Wichtig für künftige Änderungen an der UI-Modal-Logik:** neuer Code gehört in die passende `ui-*.js`-Datei, nicht zurück in `ui.js`.

- **#434** – App-Start-Crash auf allen Geräten (fehlender `ManageDataLauncherActivity`-Manifest-Eintrag nach androidbrowserhelper-Upgrade), gefixt per PR #435 (testing) + #436 (main), Versionsbump auf 1.12.5/vc30 per PR #437/#438, Release am 2026-09-05 in Play Store hochgeladen, Git-Tag `v1.12.5`. Details siehe Abschnitt „App-Start-Crash: ManageDataLauncherActivity" oben.

- **#296** – Cross-App Task Integration (MCP-Server, Firebase REST + Bot-User) am 2026-09-04 geschlossen (`wontfix`). Grund: Die vorgeschlagene Architektur hätte ein langlebiges Refresh-Token eines Bot-Users im Klartext auf fremden Rechnern (`claude_desktop_config.json`) gespeichert – zusammen mit dem ohnehin öffentlichen Firebase-API-Key eine dauerhaft vergrößerte Angriffsfläche, die auch App Check nicht vollständig entschärft. Bei ohnehin niedriger Priorität steht der Aufwand nicht im Verhältnis zum Risiko. Bei erneutem Bedarf: Ansatz mit kurzlebigen, serverseitig ausgegebenen Tokens statt lokal gespeichertem Dauer-Credential evaluieren.

- **2026-09-03 – Dependabot-Aufräumen:** 8 offene Dependabot-PRs (#418–#425) direkt auf `main` gemergt (CI grün, `review-gate` konfliktfrei): GitHub-Actions-Bumps (setup-node, setup-java, upload-artifact, beide `project-templates`-Reusable-Workflows), sowie npm-Bumps fast-uri, browserslist und die minor-and-patch-Gruppe (sentry/browser, eslint, happy-dom). Damit **Issue #428** (5 High-Severity-Alerts) geschlossen – fast-uri 3.1.7 und browserslist 4.28.8 decken laut Release-Notes alle 5 CVEs ab.
  - **Major-Bumps bewusst nicht gemergt** (siehe eigener Abschnitt „Blockierte Major-Dependency-Bumps" unten): #426 (Vite 7→8) und #427 (TypeScript 5→7). Beide PRs bleiben offen, kein Handlungsbedarf bis das Ökosystem nachzieht bzw. jemand den Vite-Config-Fix macht.
  - **Wichtig für künftige Dependency-Update-Läufe:** Dependabot-PRs für dieses Repo zielen alle auf `main` (kein `testing`-Zwischenschritt möglich, da Dependabot immer gegen den Default-Branch arbeitet). Trotzdem gilt die GLOBAL-POLICY-Regel „Merge auf main nur mit expliziter schriftlicher Freigabe" – vor jedem Dependabot-Merge-Batch erst den Nutzer fragen, auch wenn CI grün ist.

- **2026-09-07 – Dependabot-Batch #445–#450:** Sechs neue Dependabot-PRs gegen `main` (strukturell normal, siehe oben). Vier reine CI-/Patch-Bumps ohne Build-Relevanz nach grünem CI und Freigabe gemergt: #445 (peaceiris/actions-gh-pages 3→4), #446 (actions/checkout 5→7), #447 (android-actions/setup-android 3→4), #448 (minor-and-patch-Gruppe, 5 Updates). #449/#450 (vitest-Ökosystem 4→5) reihen sich als drittes Beispiel in „Blockierte Major-Dependency-Bumps" ein – siehe dort für den Root Cause (Peer-Dependency-Konflikt plus Node-Versions-Anforderung).

- **PR #411** – #409 (fehlgeschlagene Backup-Versuche wurden als Erfolg angezeigt) und #408 (uneindeutige Daten-Button-Labels) behoben, auf `testing`. `trackBackupFailure()` schreibt den Fehlversuch jetzt in einen eigenen Key `lastBackupAttempt` statt in `lastAutoBackup`; die Anzeige hängt bei bekanntem Fehlschlag „· letzter Versuch fehlgeschlagen" an. Export/Import-Buttons benennen jetzt das Format (`Export (JSON)`/`Import (JSON)`), der .ics-Import nennt den Zweck (`Aus Apple Erinnerungen importieren (BETA)`). **Noch offen:** Release-PR `testing` → `main`, danach schließen sich #409/#408 nicht automatisch (Merge-Ziel war `testing`, nicht der Default-Branch) – beim Release-PR explizit „Closes #409"/„Closes #408" mitgeben oder manuell schließen.

- **#385 / #348 / #351 / #266** – vier Issues waren bereits vor dem 2026-08-27-Rollout erledigt, standen aber noch in der Backlog-Tabelle (erst beim Abgleich gegen GitHub am 2026-08-28 aufgefallen): #385 (Robustheits-Lücken aus PR #382-Review: Bulk-Save über Offline-Queue/Retry, Notizen-Migration Gast→Login + im JSON-Backup, Click-Suppress nach Long-Press) in PR #390; #348 (Dependency-Updates Patch-Level + `npm audit fix`, 0 vulnerabilities) in PR #391; #351 (Import von Apple-Reminders-.ics-Export, sichtbarer Button in Einstellungen → Daten, später als BETA markiert in PR #395) in PR #392; #266 (JSDoc für ~34 zuvor undokumentierte Exports in 10 Modulen) in PR #393.

- **#396 / #359 / #404** – Cloud-Backup auf Firestore migriert (PR #403), per Release #407 auf `main`, Security Rules am 2026-08-27 nach Produktion deployt. Rollout #404 vollständig durch: Backup, Restore, Cross-Device-Anzeige und Rotation in Produktion verifiziert. Architekturentscheidung ist Option 1 (Firestore), kein Blaze-Upgrade. Aus dem Rollout entstanden #406, #408 und #409

- **PR #383** – `updateTaskInFirestore()` löscht geleerte optionale Felder jetzt explizit per `deleteField()` (`completedAt`, `recurring`, `dueDate`, `category`; `notes` war seit PR #373 schon korrekt). Vorher blieb ein im Edit-Dialog geleertes Feld wegen `merge: true` in Firestore stehen und tauchte nach dem Reload wieder auf; `completedAt` verfälschte zusätzlich die Metriken. Nur der Firebase-Modus war betroffen. Gefunden beim Review von PR #382, siehe Abschnitt „Optionale Task-Felder löschen" oben
- **PR #378** – Bestehende Aufgaben lassen sich per Klick auf den Task-Text im wiederverwendeten Quick-Add-Modal bearbeiten (Prefill + `updateTask()` statt neuer Aufgabe); siehe Abschnitt „Bestehende Aufgaben bearbeiten" oben
- **#368** – `androidbrowserhelper` 2.5.0 → 2.7.2 angehoben, behebt Play-Console-Meldung zu deprecated Edge-to-Edge-APIs (`setStatusBarColor`/`setNavigationBarColor`) in der TWA-Library; kein eigener App-Code betroffen; siehe Abschnitt „Edge-to-Edge / Android 15 API-Deprecations" oben (PR #374, gemerged)
- **#337** – `saveAllTasks()` nutzt jetzt `saveAllTasksToFirestore()` (Firestore `writeBatch`, gechunkt à 500 Ops) statt sequentieller Einzel-Writes; bestehende Storage-Exports unverändert importierbar, siehe Abschnitt „Performance: saveAllTasks() per Firestore-Batch" oben (PR #374, gemerged)
- **#367** – blanket `-keep class androidx.** { *; }` aus `proguard-rules.pro` entfernt (PR #375, gemerged); Gerätetest mit v1.12.6/vc31 am 2026-12-17 bestanden, siehe Abschnitt „R8/ProGuard-Optimierung" oben
- **#330** – `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }` in `ci-cd.yml`, `pr-review.yml`, `standards-audit.yml`, `mergeability.yml`, `build-android.yml`, `cache-cleanup.yml` ergänzt (Vorlage: `deploy-unified.yml`), verhindert redundante Parallel-Läufe bei schnell aufeinanderfolgenden Pushes (PR #360). Umsetzung bereits auf `testing`; das GitHub-Issue war nur nicht geschlossen worden.
- **#352 B1–B3** – Design-Tokens konsolidiert (`--primary-color`/`--primary`/`--primary-rgb`/`--hover-bg` echt definiert), Onboarding mit dismissable Demo-Tasks + Quadranten-Erklärung + freundlichen Empty States (`js/modules/onboarding.js`), „Erledigt"-Micro-Interaction + klareres Drag-Feedback (Segment-Dimming), siehe Abschnitt „Design-Tokens, Onboarding & Micro-Interactions" oben
- **PR #346** – Quick-Add-Modal verschlankt: Icon-Toggles für Wiederholung/Fälligkeit (Stil des Fokus-Modus-Toggles), Cancel-Button entfernt, Add-Button durch OK neben dem Eingabefeld ersetzt
- **#179** – Export CSV/Markdown, Smart Suggest (Quadrant-Vorschlag), Matrix-Verteilung in Metriken (PR #332, gemerged 2026-06-19)
- **#257** – `docs/last-backup.txt` mit letztem manuellen Export-Datum erstellt
- **#264** – Test-Coverage auf 80%+ angehoben; vitest-Schwellenwerte auf 80%; Badge in README
- **#286** – Falscher Testname in `render-resilience.test.js` korrigiert; echter Skip-Test ergänzt
- **#232** – War bereits als geschlossener PR erledigt (docs-Konsolidierung, 2026-02-20)

Epic #95 (Production-Grade Dev Setup) wurde am 2026-05-30 als `completed` geschlossen. Die vier offenen Punkte daraus sind in #263–#266 erfasst.

## Bekannte Eigenheiten

- Beim Rebase von `main`-basierten Branches auf `testing` gibt es Konflikte in `AndroidManifest.xml` und `colors.xml`, weil `testing` die Farb-Struktur grundlegend überarbeitet hat (alles `#000000`, keine `colorPrimary` mehr).

<!-- GLOBAL POLICY:START -->
## Backup-Modell (Testphase seit 2026-12-17) – hier später weitermachen

Synology Drive soll den Projektordner (inkl. `node_modules`) künftig **nicht** mehr
synchronisieren. Gesichert wird nur noch, was nicht in Git liegt (Keystore, credentials,
`aab-archive/`, `docs/private/`, Store-Assets): unter `private/` – ein gitignorter Symlink auf
`~/Documents/Programmierung/_private/<Repo>/`, den Drive sichert.

- **Stand:** Pilot nur in EnergyPriceGermany (PR #584). Dieses Repo ist **noch nicht** umgestellt.
  Signing-Keystores liegen bereits zentral in `_private/Keystore/`; `Projects/Keystore` ist ein
  Symlink darauf, bestehende Pfade funktionieren weiter.
- **Weiter erst nach** dem nächsten erfolgreichen Android-Build über die neuen Pfade. Dann:
  Regel in project-templates, Skript `link-private.sh`, dieses Repo umstellen (Pfade in
  CLAUDE.md/Skripten/Skills auf `private/…`), zuletzt `/Programmierung/Projects` in Drive abwählen.
- **Fallstrick:** Einen von Drive synchronisierten Ordner nie in einem Schritt durch einen
  gleichnamigen Symlink ersetzen – Drive legt dann eine `…_Conflict`-Kopie an und holt den leeren
  Ordner zurück. Erst verschieben, Drive-Sync abwarten, dann Symlink setzen.

## [GLOBAL POLICY]

> Automatisch synchronisiert aus project-templates (Issue #7). Nicht manuell editieren –
> Änderungen hier werden beim nächsten Sync überschrieben. Quelle anpassen statt lokal.

- PRs immer gegen `testing`, nie direkt gegen `staging` oder `main`
- Merge auf `main` nur mit expliziter schriftlicher Freigabe
- `--delete-branch` nur für Feature-Branches (nie staging/testing)
- **Lokales Branch-Cleanup:** `main` und `testing` NIE löschen — auch nicht beim Bulk-Delete verwaister `[gone]`-Branches. Ein fehlender `origin/main`/`origin/testing` ist ein **wiederherzustellender Defekt** (lokal behalten, nach origin zurückpushen), kein Aufräum-Signal.
- `--no-verify` nur auf explizite Bitte
- **Vor jedem Push: lokale Tests ausführen** (`npm test` bzw. projektspezifischer Test-Befehl) – kein Push ohne grüne lokale Tests
- **Kein Merge bei CI-Fail** – Branch Protection erzwingt das technisch; nie mit `--admin` umgehen außer auf explizite Bitte
- **Zugehöriges Issue beim Merge schließen** (Issue #111): `Closes #X` im PR-Body greift nur beim Merge in den Default-Branch (`main`) — bei PRs nach `testing` also **nie**. Das Issue nach dem Merge manuell schließen (`gh issue close <N> -c "Umgesetzt in #<PR>, gemergt nach \`testing\`."`), sonst bleiben erledigte Issues offen liegen. Ausnahme: Sammel-/Meta-Issues, die ein Teil-PR nur anteilig abarbeitet — die bleiben offen. `Closes #X` trotzdem im PR-Body lassen: es erzeugt die sichtbare Verknüpfung.
- **Vor dem Start an einem offenen Issue** (Issue #152): prüfen, ob ein Branch/PR `feature/issue-<N>-*` existiert und bereits in `testing` gemergt ist (`gh pr list --state all --search "issue-<N>"`). Offene Checkboxen ≠ offene Arbeit — sonst wird Erledigtes doppelt umgesetzt.

## [ANDROID BUILD – PFLICHTREGELN]

- **Neue Node-Major-Version (#195):** Vor dem ersten Release-AAB auf einer neuen Node-Major-Version (z. B. Wechsel von `.nvmrc` 22 → 26) zuerst ein **Test-AAB** bauen – lokal, ohne Upload, auf dem Gerät installieren und durchklicken. Erst danach das reguläre Release-AAB.
- **Git-Tag** nach jedem Play-Store-Upload setzen: `git tag vX.Y.Z && git push origin vX.Y.Z` – der Tag markiert den tatsächlich veröffentlichten Stand und dient als Changelog-Baseline für den nächsten Build
- **EAS Local Build (DrawFromMemory):** Workingdir vor jedem Build leeren: `rm -rf ~/tmp/eas-build && mkdir -p ~/tmp/eas-build` – ein nicht-leeres Verzeichnis bricht den Build sofort ab
- **Disk-Check vor jedem Android-Build: mind. 20 GB frei**, sonst abbrechen. Der Gradle-Cache wird nach jedem Build geleert (siehe nächster Punkt), der Build lädt ~7 GB Abhängigkeiten neu und braucht zusätzlich Platz für native Builds (Skia/CMake, EAS-Arbeitskopie ~6 GB). 16 GB Start-Puffer reichten am 2026-12-15 nur knapp. Freigegeben ohne Rückfrage: `npm cache clean --force && rm -rf ~/.npm/_npx`; alles andere (Docker, `node_modules`, SDK-Teile) nur nach Rückfrage
- **Build-Caches nach erfolgreichem Release-Build freigeben:** Releases kommen ca. 1×/Monat oder seltener – `~/.gradle/caches`, EAS-Arbeitskopie und generierte `android/`-/`build/`-Ordner nach Build + Archivierung löschen (`~/.gradle/wrapper`, Keystores, `aab-archive/` bleiben). Bei fehlgeschlagenem Build Caches behalten. Im Android-SDK nur die tatsächlich genutzte NDK-Version behalten (je ~2,4 GB). Ablauf: `build-android`-Skill, Schritt 11
- **JAVA_HOME** für EAS/Expo-Builds explizit auf Android Studio JBR setzen: `export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`
- **Gradle-Lock nach Absturz:** Bei "Cannot lock file hash cache"-Fehler Daemons stoppen: `pkill -f GradleDaemon`, dann Workingdir leeren und neu starten
- **AAB-Archiv:** Gebaute Release-AABs in einem **gitignored** `aab-archive/`-Verzeichnis im Repo-Root ablegen (in `.gitignore` aufnehmen – AABs sind 3–110 MB und gehören nie in die Git-History). Benennung: `<Projekt>-vX.Y.Z-vc<versionCode>-YYYY-MM-DD.aab`. **Retention: max. 2 Dateien** (aktuelles Release + ein Vorgänger für schnelles Rollback); ältere AABs löschen. Der Git-Tag `vX.Y.Z` ist die eigentliche Release-Baseline – ältere AABs lassen sich daraus jederzeit neu bauen.

## [CLAUDE.MD-WARTUNG]

- **CLAUDE.md bleibt bei maximal 300 Zeilen** (Issue #160): Sie wird bei jeder Session vollständig in den Kontext geladen. Beschreibt ein Abschnitt einen konkreten Vorfall, gehören maximal 2-3 Zeilen (Kernregel + kurzer Auslöser-Kontext) + ein Link auf `docs/private/INCIDENTS.md` hinein; aktuell gültiges Architektur-/Prozesswissen, das kein Vorfall ist, aber zu ausführlich für CLAUDE.md, gehört in versionierte `docs/*.md`-Dateien (z. B. `docs/ARCHITECTURE.md`). Die Schwelle ist ein Prüf-Auslöser, kein Zwang, bewusst dort gehaltenes, aktuelles Architekturwissen aus CLAUDE.md zu verdrängen. Aktiv gekürzt wird erst ab 500 Zeilen; Dateien zwischen 300 und 500 Zeilen werden im Turnus nicht angefasst. Ausführlicher Prozess, Checkliste und Stand pro Projekt: https://github.com/S540d/project-templates/blob/main/dev-standards/claude-md-maintenance.md
- **`docs/private/INCIDENTS.md` ist bewusst gitignored** — reine lokale Gedächtnisstütze wie Memory, kein Teil des geteilten Repo-Zustands. In jedem Projekt mit dieser Datei muss `.gitignore` einen Eintrag `docs/private/` enthalten; existiert die Datei bereits versioniert (z. B. als `docs/INCIDENTS.md`), gehört sie nach `docs/private/` verschoben und per `git rm --cached` aus dem Tracking genommen.
- **Regelmäßig `/simplify` auf CLAUDE.md ausführen**, nicht nur einmalig beim Überschreiten der Schwelle — Ziel ist dauerhaft niedriger Token-Verbrauch pro Session statt zyklischem Anwachsen und Zurückkürzen in großen Sprüngen.

## [CODE HEALTH AUDIT]

- **Wiederkehrendes Code-Health-Audit** (Ballast/Architektur: God Components, Boilerplate-Duplikation, toter Code, Dependency-Bloat, Test-Integrität, Design-Konsistenz, Bundle-Größe) alle ~3 Monate oder ~15 gemergte Feature-PRs (je nachdem was zuerst eintritt). Checkliste + Ablauf: https://github.com/S540d/project-templates/blob/main/dev-standards/code-health-audit.md — Ergebnis ist immer ein Issue im jeweiligen Projekt-Repo, nie in project-templates.

## [SIMPLIFY-AUDIT]

- **Wiederkehrender `/simplify`-Durchlauf auf den Quellcode** (Reuse, Simplification, Efficiency, Altitude) alle ~3 Monate oder ~15 gemergte Feature-PRs (je nachdem was zuerst eintritt), gleiche Kadenz wie das Code-Health-Audit. Anders als dieses wendet er die Fixes direkt an: Ergebnis ist ein PR gegen den projektüblichen Ziel-Branch, nur kleine, verhaltensneutrale Refactorings (bei Unsicherheit Finding auslassen). Ablauf: https://github.com/S540d/project-templates/blob/main/dev-standards/simplify-audit.md

## [ÜBER-ABSCHNITT]

- **Einheitlicher „Über"-Abschnitt im Settingsmenü** (Issue #150): Jedes Web-Projekt zeigt „Über" als Eintrag in einem `⋮`-Settingsmenü (kein Footer — wird bei Bedarf neu angelegt, auch für aktuell menülose Projekte). Fester Vollausbau: App-Name, Version, Impressum, Datenschutz, Quellcode, Play Store, Feedback — nicht zutreffende Felder werden weggelassen, nie umsortiert. Spezifikation: https://github.com/S540d/project-templates/blob/main/dev-standards/about-section.md — Umsetzung ist immer ein Issue im jeweiligen Projekt-Repo, nie in project-templates.

## [CI – CACHE-CLEANUP]

- **Cache-Cleanup-Workflow** (`.github/workflows/cache-cleanup.yml`) in jedem Repo mit GitHub-Actions-Caches: löscht wöchentlich (So 03:00 UTC) bzw. on-demand alle Action-Caches älter als der jeweils letzte Lauf. GitHub-Limit ist 10 GB pro Repo – ohne Cleanup laufen Build-Caches (node_modules, Gradle, Expo) voll und verdrängen frische Einträge. Vorlage: `cache-cleanup.yml` in project-templates.

## [COMMUNITY-STANDARDS]

- **Einheitliche Community-Dateien** (Issue #196): `CODE_OF_CONDUCT.md` und `CONTRIBUTING.md` liegen **zentral** in `S540d/.github` und gelten für alle Repos ohne eigene Datei — keine projekteigenen Kopien anlegen. `SECURITY.md` (Vorlage `automation-templates/SECURITY.md`) und `LICENSE` liegen je Repo. Lizenz-Standard ist **PolyForm Noncommercial 1.0.0** (`package.json`: `PolyForm-Noncommercial-1.0.0`); Drittinhalte mit eigener Lizenz separat ausweisen.
- **Keine Issue-/PR-Templates** (`.github/ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE*`): werden nicht genutzt und nicht angelegt. Checklisten gehören nach `docs/`, nicht nach `.github/ISSUE_TEMPLATE/`.
- **Repo-Description** (GitHub-Einstellung) ist gesetzt und enthält **nur funktionale Hinweise für Anwender** (eine Zeile, kein Tech-Stack, keine Setup-/Clone-Hinweise).
<!-- GLOBAL POLICY:END -->

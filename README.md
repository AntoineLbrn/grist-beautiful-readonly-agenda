# grist-beautiful-readonly-agenda

This grist widget is an upgrade of default agenda widget. Using same base
library ([fullcalendar](https://fullcalendar.io/)). It has following additional
features :

- beautiful layout rather than card view when clicking on events
- card-style list view with event date, time, details and per-event calendar export
- optional configuration column to enable or disable event visibility
- list view hides rows with neither a title nor a type (an event row is shown only if it has at least a title or a type, even if it has a date and is visible)
- optional event location and link
- optional event tags from a Text or ChoiceList column, shown as small badges in event details and list cards
- ICS export for importing events into Outlook or Google Calendar
- optional event image from an Attachments column
- today button rendered as a home icon (aria-label and tooltip "Aller à aujourd'hui", keeps its "go to today" action)
- week view ("Semaine") in addition to month calendar and list views - its day cells stretch to fill the available vertical space and event titles wrap over several lines; week-day cells are twice as tall as the original layout (min-height 340px on desktop, 260px on screens ≤ 600px) and their event chips are enlarged: padding 6px 8px, border-radius 7px, title 14px (wrapping on up to 3 lines), time label 12px bold and 4px vertical gap between stacked events (month view keeps its compact single-line chips unchanged)
- list view heading showing the currently displayed period (e.g. "Événements · Décembre 2026") or the exact date range (e.g. "15 – 21 décembre 2026")
- full-day events ("Journée" in the list view) keep the label on a single line inside the date tile: a specific rule (.agenda-list-date-time.is-all-day) slightly reduces the font-size (19px desktop / 17px mobile) when the event has no time, so "Journée" fits the tile width (82px desktop / 64px mobile) without touching the borders; timed events (e.g. "14:30") are unaffected
- toolbar tag filter button (funnel icon, lucide style) placed right after the home button: it only appears when at least one tag is present in the displayable events **and** the widget configuration option "Afficher le filtre par tags" is enabled (checked by default); clicking it opens a drop-down popup listing all available tags (collected across all displayable events, sorted, unique) as checkboxes **checked by default: by default all tags are checked, so nothing is filtered and everything is shown**; as long as the selection covers all available tags (initial state or after "Réinitialiser"), it is automatically re-synchronized on every data refresh, so tags newly arriving in the data are checked at once; the filter is active **only** when the selection is a strict subset of the available tags (checking/unchecking filters the agenda live with OR logic: an event stays visible if it carries at least one selected tag; **when the filter is active, events without any tag are hidden** - deliberate choice); "Tout effacer" unchecks every tag (empty selection -> filter active -> no event shown, the "Aucun événement à afficher" message appears); "Réinitialiser" re-checks everything and returns to the default state (everything shown); the popup closes on outside click, Escape or view change; the click is handled by a delegated listener on `document` (`closest(".fc-tagFilter-button")`) and the popup is attached to `<body>` in `position: fixed` (positioned on open), so the filter stays fully usable no matter how many times FullCalendar re-renders its toolbar (view switches, prev/next/today navigation) - this fixes a bug where the button became unclickable after switching to the week view
- widget configuration option "Afficher le filtre par tags" (checkbox in the widget's settings panel, enabled by default): uncheck it to hide the toolbar tag filter button entirely (even when tags exist); lives in the standard Grist `#settings` block (`data-option="showTagFilter"`, consumed through `grist.onOptions`)
- URL pre-filtering: the tag filter can be pre-checked from the widget URL with the `tags` query parameter (e.g. `?tags=Atelier,Conf%C3%A9rence`; values are comma-separated and URL-decoded, several `tags` parameters are merged); unknown tags are silently ignored, the preset is applied once at first render (before the default all-checked state) and the user can still adjust the selection afterwards (see "URL parameters" below)
- initial calendar view from the widget URL with the `view` query parameter (e.g. `?view=week`): `week` opens the calendar in week view, `month` in month view, `list` in list view; unknown or absent value -> month view (the default); the view is applied once, at calendar construction (the calendar is never rebuilt), afterwards the user can switch views from the toolbar as usual
- toolbar tag filter button override: `showTagFilter=0` (or `false`, `off`) forces the button to be hidden and `showTagFilter=1` (or `true`, `on`) forces it to be shown, regardless of the widget configuration option "Afficher le filtre par tags" — when present, the query parameter **takes precedence over the configuration option** (absent or invalid value -> the configuration option applies)
- date window from the widget URL with `dateMin` and `dateMax` (e.g. `?dateMin=2026-01-01&dateMax=2026-12-31`): inclusive bounds applied to the event's **start date** only — an event starting before `dateMin` is hidden even if it extends into the window, an event starting after `dateMax` is hidden too; invalid or absent values are ignored (that bound does not filter); `dateMin` > `dateMax` shows nothing; combined with `tags` in AND (see "URL parameters" below)
- hide the whole calendar toolbar from the widget URL with `hideToolbar=1` (or `true`, `on`): month navigation, the home button, the tag filter button, the view selector and the calendar title all disappear, leaving the view pinned to its initial view (a static "wall" display, typically combined with `dateMin`/`dateMax`) — the widget's own list heading (`#list-heading`) is not affected (see "URL parameters" below)

## URL parameters

All the parameters below are optional and are read **once, at widget load**. They must be part of the URL **actually loaded by the widget** (the widget iframe's own URL): in an external iframe integration (see below) add them directly to the iframe's `src`; inside Grist itself, add them to the custom widget URL (the URL used when creating the custom widget) — query parameters added to the surrounding Grist page URL are **not** forwarded to the widget iframe.

General notes:
- values are URL-decoded, so spaces and accented characters must be URL-encoded (`%20`, `%C3%A9`, ...)
- boolean-style parameters (`showTagFilter`, `hideToolbar`) accept `0` | `false` | `off` (off/negative) and `1` | `true` | `on` (on/positive), case-insensitive
- unknown or invalid values fall back to the parameter's documented default

### `tags` — pre-checked tag selection (pre-filter)
- Values: comma-separated tag names (e.g. `?tags=Atelier,Conf%C3%A9rence`); several `tags` parameters are merged, so `?tags=Atelier&tags=Conf%C3%A9rence` is equivalent to `?tags=Atelier,Conf%C3%A9rence`
- Default: absent or empty -> default behavior unchanged (all tags checked)
- Effect: the selection is pre-set, at first render, to the intersection of the requested tags and the tags actually present in the displayable events; tags that do not exist in the data are **silently ignored**
- If none of the requested tags exists, the selection is empty: the filter becomes active and nothing is shown (the "Aucun événement à afficher" message appears) — deliberate choice
- The preset is applied only once, at first render; afterwards the user can adjust the selection in the tag filter popup as usual
- Notes: spaces -> `%20`, accents -> `%C3%A9`, ... (`Conférence` -> `Conf%C3%A9rence`); tag names are compared verbatim (case-sensitive) after decoding

### `view` — initial calendar view
- Values: `week` | `month` | `list` — **case-sensitive** (`Week` or `WEEK` are treated as unknown)
- Default: `month` (unknown or absent value)
- Effect: `week` opens the calendar in week view, `month` in month view, `list` in list view; applied only at calendar construction (the calendar is never rebuilt), afterwards the user can switch views from the toolbar as usual (unless `hideToolbar` is set, see below)

### `showTagFilter` — force the tag filter button visibility
- Values: `0` | `false` | `off` -> hidden ; `1` | `true` | `on` -> shown (case-insensitive)
- Default: the widget configuration option "Afficher le filtre par tags" (checked by default)
- Precedence: when present, the URL parameter **overrides** the configuration option; absent or invalid -> the configuration option applies (URL > configuration)
- Effect: `?showTagFilter=0` hides the button even if the option is checked; `?showTagFilter=1` shows it even if the option is unchecked (the button still only appears when at least one tag exists in the data)

### `dateMin` / `dateMax` — date window (bounds on the event start date)
- Values: `YYYY-MM-DD` (e.g. `?dateMin=2026-01-01&dateMax=2026-12-31`); each bound is optional and independent (only `dateMin`, only `dateMax`, or both)
- Effect: an event is shown only if its **start date** (the date part of its start, after Grist normalization) is `>= dateMin` **and** `<= dateMax` — bounds inclusive
- The max bound includes the whole day of `dateMax`: an event starting at 23:59 on `dateMax` is kept
- Only the start is used to decide: an event that starts before `dateMin` but extends into the window is **excluded** (deliberate choice, documented)
- If `dateMin` > `dateMax` (inverted bounds), **nothing is shown** (the "Aucun événement à afficher" message appears)
- Invalid values (wrong format, non-existent date such as `2026-02-31`, empty) are ignored: that bound simply does not filter
- Notes: bounds are treated as **local days** (the widget's time zone, not UTC); this is a display filter, it does not change the calendar navigation and applies to all views (month, week, list); combined with `tags` in AND (an event must match both)

### `hideToolbar` — hide the whole top calendar bar
- Values: `0` | `false` | `off` -> visible ; `1` | `true` | `on` -> hidden (case-insensitive)
- Default: visible (absent or invalid value)
- Effect: with `?hideToolbar=1` the whole FullCalendar toolbar disappears: month navigation (prev/next), the "today" home button, the tag filter button, the view selector (Calendrier / Semaine / Liste) and the calendar title
- The view stays frozen on the initial view (`view` parameter, default `month`): with no toolbar there is no navigation — that is the purpose (e.g. a static "wall" display combined with `dateMin`/`dateMax` and `tags`)
- Not affected: the widget's own list heading `#list-heading` ("Événements · ...") still shows in list view; the event popup still works. Note: the tag filter button is part of the toolbar, so it is hidden too — use `tags` in the URL to pre-filter

### Example — complete URL (commented)

`https://antoinelbrn.github.io/grist-beautiful-readonly-agenda/?view=week&tags=Atelier,Conf%C3%A9rence&dateMin=2026-01-01&dateMax=2026-12-31&showTagFilter=0&hideToolbar=1`

| Part | Meaning |
|---|---|
| `view=week` | opens the calendar in week view (case-sensitive) |
| `tags=Atelier,Conf%C3%A9rence` | pre-checks the tags `Atelier` and `Conférence` (URL-decoded; unknown tags ignored) |
| `dateMin=2026-01-01` | keeps only events starting on or after 2026-01-01 |
| `dateMax=2026-12-31` | keeps only events starting on or before 2026-12-31 (inclusive, up to the end of the day) |
| `showTagFilter=0` | forces the tag filter button hidden (URL overrides the configuration option) |
| `hideToolbar=1` | hides the whole calendar toolbar; with the view pinned to `week` and the date window set, the widget acts as a static display |

Minimal "wall" example: `https://antoinelbrn.github.io/grist-beautiful-readonly-agenda/?view=list&dateMin=2026-01-01&dateMax=2026-06-30&hideToolbar=1` — a static list of the events of the first half of 2026, without any navigation chrome.

## Setup

### New Page

Add new page -> custom widget -> copy that URL :
https://antoinelbrn.github.io/grist-beautiful-readonly-agenda/

### Plugin integration

On the right side configuration panel, choose and map these columns:

- `start`: required Date or DateTime
- `end`: optional Date or DateTime
- `title`: required Text
- `description`: optional Text
- `visibility`: optional Bool (`false` hides a row)
- `type`: optional Text or Choice
- `contact`: optional Text
- `location`: optional Text; shown in event details and list cards
- `link`: optional Text containing an `http://` or `https://` URL, shown in event details
- `image`: optional Attachments column; the first attached image is shown in event details and as a filtered date-tile thumbnail in list view
- `tags`: optional Text or ChoiceList column; a single string (Text column) or a list of strings (ChoiceList column), shown as small badges in event details and list cards

In the list view, use **Ajouter au calendrier** on an event card, or **Exporter cet événement (.ics)** in its details, to download an `.ics` file for that event only. Import it into Outlook or Google Calendar. This is a file export, not an automatic ongoing synchronization.

## External integration

### Access rules

Please make sure that access rules are opened in viewer access for your event table.

### Iframe

For an iframe integration, i recommand to crop a portion on the top of the page
:

```
<div style="position: relative; width: 100%; height: 600px; overflow: hidden; border-radius: 8px; border: 1px solid #e5e7eb;">
    <iframe
    style="
      position: absolute;
      top: -55px;
      left: -80px;
      width: calc(100% + 120px);
      height: calc(100% + 95px);
      border: none;
    "
    src="[YOUR_GRIST_URL]/o/docs/[YOUR_GRIST_WORKSPACE]/[YOUR_GRIST_DOCUMENT]/p/[PAGE_NUMBER_OF_AGENDA]?embed=true&amp;themeAppearance=light&amp;themeSyncWithOs=false&amp;style=singlePage">
    </iframe>

</div>
```

# grist-beautiful-readonly-agenda

This grist widget is an upgrade of default agenda widget. Using same base
library ([fullcalendar](https://fullcalendar.io/)). It has following additional
features :

- beautiful layout rather than card view when clicking on events
- card-style list view with event date, time, details and per-event calendar export
- optional configuration column to enable or disable event visibility
- optional event location and link
- ICS export for importing events into Outlook or Google Calendar
- optional event image from an Attachments column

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

In the list view, use **Ajouter au calendrier** on an event card, or **Exporter cet événement (.ics)** in its details, to download an `.ics` file for that event only. Import it into Outlook or Google Calendar. This is a file export, not an automatic ongoing synchronization.

## Événements longs dans la vue Calendrier (bandes de fond)

Les événements « journée entière » d'une durée **supérieure ou égale à 7 jours**
(typiquement des expositions d'environ un mois) sont affichés dans la vue
**Calendrier** (vue mois) comme de **simples bandes de couleur** derrière la grille,
sans texte : ils ne consomment ainsi plus une rangée entière sur chacun de leurs jours.

- **Vue Calendrier (mois)** : bande de fond colorée sur la plage des dates, avec une
  pastille blanche au premier jour affichant le titre (tronqué si nécessaire). Le titre
  complet apparaît au survol de la bande (info-bulle native).
- **Clic** : cliquer sur la bande ou sur la pastille du premier jour ouvre la fenêtre de
  détails habituelle (titre, dates, description, image, lien, export ICS…).
- **Vue Liste** : l'événement reste une **carte normale et complète** (titre, dates,
  description, image, bouton « Ajouter au calendrier ») — le rendu en bande de fond
  n'existe pas en vue liste.
- Événements courts et événements datés/heurés (`DateTime`) : comportement inchangé.

Le seuil de 7 jours est paramétrable dans le code : constante
`LONG_EVENT_THRESHOLD_DAYS` en tête du script d'`index.html` (augmenter pour réserver
le rendu « bande » aux événements encore plus longs, diminuer pour l'appliquer plus tôt).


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

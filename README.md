# grist-beautiful-readonly-agenda

This grist widget is an upgrade of default agenda widget. Using same base
library ([fullcalendar](https://fullcalendar.io/)). It has following additional
features :

- beautiful layout rather than card view when clicking on events
- list view of future events
- optional configuration column to enable or disable event visibility

## Setup

Add new page -> custom widget -> copy that URL :
https://antoinelbrn.github.io/grist-beautiful-readonly-agenda/

On right side configuraiton panel, chose columns for :

- start
- end
- title
- description
- visibility
- type (for example if you want to split events by topics, fields or group. can
  be string or single-choice column type)
- contact

## External integration

For an iframe integration, i recommand to crop a portion on the top of the page
:

```
<div style="position: relative; width: 100%; height: 600px; overflow: hidden; border-radius: 8px; border: 1px solid #e5e7eb;">

    <iframe style="position: absolute; top: -95px; left: 0; width: 100%; height: calc(100% + 95px); border: none;" src="[YOUR_GRIST_URL]/o/docs/[YOUR_GRIST_WORKSPACE]/[YOUR_GRIST_DOCUMENT]/p/[PAGE_NUMBER_OF_AGENDA]?embed=true&amp;themeAppearance=light&amp;themeSyncWithOs=false&amp;style=singlePage"></iframe>

</div>
```

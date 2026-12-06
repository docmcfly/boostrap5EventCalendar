# Simple month event calendar (for boostrap 5)

It is a simple month calendar based on boostrap 5 and this calendar can display events.

## Change log

* 2.0.0 :: UPD :: Breaking change: jQuery is no longer required (plain DOM API). The selector can also be a DOM element. Event titles, responsible persons and texts are HTML-escaped. Fix: events outside the displayed grid and the details of overlapping events.
* 1.7.0 :: UPD :: The calendar supports canceled events and the event coloring is adjusted.
* 1.6.0 :: UPD :: Add an appointment counter.
* 1.5.1 :: FIX :: The calendar can display open-ended events correctly.
* 1.5.0 :: UPD :: Update the details layout.
* 1.4.1 :: FIX :: Fix monthSelectorsReference method.
* 1.4.0 :: UPD :: Update the details layout.
* 1.3.0 :: UPD :: You can set the initial start date.
* 1.2.0 :: UPD :: You can set how many months you can navigate backward or froward.
* 1.1.0 :: UPD :: Simplify  the month update api and add helper functions.

![Screenshot main view,](docs/imgs/screenshot-main.png)

## Demo

[Simple demo](https://raw.githack.com/docmcfly/boostrap5EventCalendar/main/docs/demo/index.html)

## An practice example

I wrote the calendar for another project and tried to make the calendar as universal as possible. The other project is a Typo3 extension for borrowing objects.
What you can see is the possibility to download events from other months via AJAX. You can see that here: [cyLending/Resources/Private/Partials/Calendar.html](https://github.com/docmcfly/cyLending/blob/main/Resources/Private/Partials/Calendar.html)

Here is the link to my TYPO3 project: [Typo3 extension for object lending](https://github.com/docmcfly/cyLending).

## Instructions

1. Import Bootstrap 5 (CSS and JS) and the calendar script. jQuery is **not** needed anymore.

```html
<!-- imports bootstrap 5 css -->
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css"
    rel="stylesheet"
    integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC"
    crossorigin="anonymous">
<!-- imports bootstrap 5 js -->
<script
    src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js"
    integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM"
    crossorigin="anonymous">
</script>
<!-- imports calendar.js (adjust the path) -->
<script src="javascript/src/calendar.js"></script>
```

2. Create the target &lt;div>-tag

```html
<div id="calendar">Calendar</div>
```

3. Render the calendar (the script must run after the &lt;div> exists, e.g. place it behind the &lt;div> or run it on `DOMContentLoaded`)

```js
new Calendar('#calendar', 'en', {}).importEvents([]).renderCalendar();
```

### Parameters

* "#calendar"  is the &lt;div> tag selector (a CSS selector string or a DOM element). The calendar instance is available as `element.calendar`.
* "en" is the language (Currently english and german are supported.)
* "{}" can contain additional properties. (by example: you can add a new language or you can change colors.)
* "[]" (`importEvents`) is an array with your events. You can call `importEvents` repeatedly, e.g. to add events of other months loaded via AJAX.
* `renderCalendar()` renders the calendar.

### Event fields and HTML

* `title`, `responsible` and the texts are plain text and are HTML-escaped by the calendar.
* `description` may contain HTML. Sanitize it if it comes from an untrusted source.

### Here is a greater example

```js
  new Calendar('#calendar', 'en', {
      todayBgColor: 'pink', // today color is pink
      texts: {
        en: {
          btnToday: 'Go to today' // change the button text of today
        }
      }
    }).importEvents([
      {
        start: '2023-05-23T11:10', // start time of the event
        end: '2023-05-27T17:30',// end time of the event
        title: '🏖️ Hollidays', // the title of the event
        description: 'Tropical island', // a event description
        responsible: 'Mr. Smith', // who is responsible?
        backgroundColor: '#ffcccc',// the background color
      },
      {
        start: '2023-05-15T00:00',
        end: '2023-05-19T00:00',
        title: '🥸 Improtant job',
        description: 'Mow lawn',
        responsible: 'My daddy',
        backgroundColor: '#ccffcc',
        striped: true, // background color is striped?
      },
      {
        start: '2023-05-16',
        end: '2023-05-27T17:30',
        title: '🏴‍☠️ Seize world domination',
        description: 'Top secret',
        responsible: 'The pinky and the brain',
        backgroundColor: '#ccccff',
      },
    ]).renderCalendar();
```

### Event fields

| Field | Description |
| --- | --- |
| `start`, `end` | Start and end (`2023-05-23`, `2023-05-23T11:10` or `2023-05-23 11:10:00`). `end` may be omitted (open-ended event). |
| `title` | Title (plain text) |
| `description` | Description (HTML allowed) |
| `responsible` | Responsible person (plain text) |
| `backgroundColor` | Background color |
| `striped` | `true`: striped background |
| `canceled` | `true`: the event is shown as canceled |
| `cssClass` | Optional CSS class for the event box (instead of the background color) |
| `idx` | Optional unique id (events with the same id are replaced) |

### Properties

All properties are optional and can be overridden in the third constructor parameter:
`todayBgColor`, `primaryLightColor`, `outOfFocusColor`, `weekendColor`, `dayBoxHeight`, `withAppointmentSymbol`, `withAppointmentColor`, `displayAppointmentCounter`, `canceledAppointmentSymbol`, `maxPastMonth`, `maxFutureMonth` (a value below 0 means no limit), `currentDay` (initial date), `formatter`, `texts`, `monthSelectorsReference(calendar)` and `updateMonthButtonHook(calendar, offset)`.
See the top of [calendar.js](javascript/src/calendar.js) for defaults and comments.

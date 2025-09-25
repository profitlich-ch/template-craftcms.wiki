# CKEditor

Um Testen (`p`, `h1`, `h2`, …) eine Klasse zu geben, braucht es folgenden Code. Wichtig: Das Model darf nicht `paragraph` und und `heading1` usw. heissen, sondern muss von den Standardnamen abweichen. In der JSON Ansicht wird das als Fehler markiert («Value is not accepted. Valid values: "heading1", "heading2", …», es funktioniert aber.

`class` gibt dem Button im CKEditor einn Class, um den Button gestalten zu können. `view.classes` sind die Klassen, die dem Text zugewiesen werden (bereits im CKEditor und vor allem im Frontend).

````js
return {
  heading: {
    options: [
      {
        class: 'module-text__lead-ck',
        model: 'paragraph-leq',
        title: 'Paragraph',
        view: {
          classes: 'module-text__lead',
          name: 'p',
        },
      },
      {
        class: 'module-text__heading--2-ck',
        model: 'heading2-leq',
        title: 'Titel',
        view: {
          classes: 'module-text__heading--2',
          name: 'h2',
        },
      },
    ],
  },
  link: {
    decorators: {
      openInNewTab: {
        attributes: {
          rel: 'noopener noreferrer',
          target: '_blank',
        },
        label: 'Open in new tab?',
        mode: 'manual',
      },
    },
  },
  style: {
    definitions: [
      {
        classes: [
          'module-text__inlinelink',
        ],
        element: 'p',
        name: 'Link mit Pfeil',
      },
    ],
  },
}
````
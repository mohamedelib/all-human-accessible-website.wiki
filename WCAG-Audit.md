Lighthouse test haalt een 100% voor toegankelijkheid.

Image
Handmatige test:
"Interactive controls are keyboard focusable"
Alle interactieve controls zijn focusable met de keyboard.

"Interactive elements indicate their purpose and state"
De interactieve elementen zijn duidelijk en hebben geen verdere uitleg nodig, door het goed beschreven alt attribuut en element waarde.

"The page has a logical tab order"
De pagina heeft een logische tabvolgorde, het begint vanaf linksboven op de header en gaat van links naar rechts naar beneden.

"Visual order on the page follows DOM order"
De pagina volgt de DOM order, aangezien de tekst zo is neergezet dat het lezen vanaf boven naar beneden gaat en van links naar rechts.

"User focus is not accidentally trapped in a region"

Je kunt op de site vooruit tabben en ook terug tabben. De tabfunctie wordt nergens vastgezet. dus tab en shift + tab werkt uitstekend.

"The user's focus is directed to new content added to the page"
N.V.T.

"HTML5 landmark elements are used to improve navigation"
Ja dit is ook gebruikt. Ik heb een <main> en <nav> element gebruikt.

"Offscreen content is hidden from assistive technology"
De html heeft voor h1 <h1 class="visually-hidden">Overlegplatform Associate degree</h1> en als css:

.visually-hidden {
  position: absolute;
  left: -9999px;
}
Het is dus niet zichtbaar maar wel bruikbaar voor schermlezers.

"Custom controls have associated labels"
Alle besturingselementen zijn focusseerbaar dit kun je zien door de border om het geselecteerde element:

Image
"Custom controls have ARIA roles"
Niet van toepassing.

Keyboard toegankelijkheid:
De tab-volgorde gebruikt de DOM-order. De tabs gaan van links naar rechts en van boven naar beneden. De interactieve controls zijn focusseerbaar.

Screenreader toegankelijkheid:
De screenreader is duidelijk, alleen bij bijvoorbeeld "lees meer>>" spreekt hij ">>" als groter dan. Dit kan verwarrend zijn aangezien het meer een styling is.
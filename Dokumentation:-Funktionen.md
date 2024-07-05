## Layout & Design

Hier erfährst du alles über die optische Anpassungen von unserem Theme.

<h3>Farbanpassung</h3>

[alert style="warning"]<strong>UPDATE (18.08.2017):</strong>

Um die Farbgestaltung noch einfacher zu machen, haben wir das Color Scheme Generator-Tool entwickelt.[/alert]

Du findest in deinem Backend, unter dem Punkt <mark>Design › Customizer</mark>, einen umfangreichen Customizer zur farblichen Gestaltung deiner Seite.

Im Gegensatz zu anderen Themes haben wir die farbliche Anpassung nicht über einen Option Panel im Backend definiert, sondern arbeiten hier mit der internen WordPress Customizer API, die dir eine <strong>Livevorschau bei jeder Änderung</strong> anzeigt.

Du kannst über diesen Customizer nahezu jedes Element farblich anpassen. Die einzelnen Punkte sind übersichtlich in diverse Bereiche unterteilt.

[alert style="info"]Hinweis: Nicht jede Einstellung wird direkt in der Live-Vorschau angezeigt. Sobald du die Einstellung aber speicherst, passt sich die Vorschau an[/alert]

<hr>

## Produktverwaltung

Erfahre alles über die ausgeklügelte Produktverwaltung und deren Anwendung.

Das Anlegen und Verwalten von Produkten ist der Mittelpunkt unseres Themes und gerade dadurch auch sehr umfangreich. Damit du keine Probleme beim Einstieg hast, beschreiben wir im Folgenden, was du alles bei einem Produkt einstellen kannst.

<strong>Vorwort:</strong>

Zunächst einmal hat ein Produkt die klassischen Felder, wie eine WordPress-Seite oder ein Beitrag. Wir haben zum einen ganz oben das Feld für den Titel und darunter den TinyMCE Editor für die Beschreibung des Produkts. an der rechten Seite kannst du das Beitragsbild festlegen, welches in der Produktübersicht verwendet wird und auch als erstes Bild im Slider auf der Produktseite dargestellt wird. Darunter befinden sich - sofern angelegt - die Boxen der einzelnen Taxonomien zur Auswahl der Kategorie des Produktes.

Die nächste Box - sofern vorhanden - sind die “Details” bzw. die Eigenschaften, wenn du diese vorher über “Eigene Felder” im linken Menü definiert hast. Mehr dazu hier findest du weiter unten bei dem Punkt <mark>Produkteigenschaften.</mark>

Weiter unten auf der linken Seite findest du als erstes unter dem Content-Feld die Box <mark>Produkte</mark> mit 7 Tabs, die wir im Folgenden näher betrachten werden.

&nbsp;
<h3>Zubehör</h3>

Der Punkt Zubehör funktioniert genau wie die Auswahl der ähnlichen Produkte, erscheint jedoch in einem separaten Tab.




<h3>Galerie</h3>


In der Galerie hast du die Möglichkeit, weitere Bilder für den Slider auf Ansicht eines einzelnen Produktes zu definieren. Der Upload-Prozess funktioniert, wie alle Bilder, über die WordPress Mediathek. Auch hier lassen sich die Bilder ganz einfach per Drag‘n’Drop sortieren. Beim Klick auf ein Bild erhältst du zudem noch weitere Optionen, wie etwa den Alternativtext.

[alert style="info"]<strong>Hinweis:</strong> Einen alternativen Text (alt-tag) sollte jedes Bild haben. Gerade Suchmaschinen reagieren positiv darauf.[/alert]


<h3>Allgemein</h3>

Der erste Tab beinhaltet allgemeine Informationen über das Produkt. Neben den meist selbsterklärenden Feldern wie <mark>EAN</mark> und <mark>Preisvergleich anzeigen / verstecken</mark> gibt es ein uns bereits bekanntes <mark>Repeater Feld</mark>, in dem wir mehrere Preise anlegen können.
Was den Aufbau angeht, starten wir zum einen mit dem <mark>Preis</mark>, der überall im Frontend ausgegeben wird. Sollte das Produkt einen Rabatt haben, können wir das Feld <mark>Alter Preis</mark> ebenfalls ausfüllen. Dieser Preis wird dann klein und durchgestrichen neben dem eigentlichen Preis angezeigt.

Gerade für jemanden, der internationale Shops aufbauen möchte, oder vereinzelt auf z.B. US-Shops verweisen möchte, kann die Währung natürlich anpassen.

Das nächste Feld, der <strong>Hinweis</strong>, überschreibt den globalen Hinweis der Unter <mark>Optionen › Produkte › Preise › Hinweis</mark> unterhalb des Preises definiert wird. Ebenfalls sinnvoll, wenn es sich um ein Produkt aus dem Ausland handelt und die MwSt. so nicht stimmt.

Möchtest du dort keine Information stehen haben, kannst du den <strong>Hinweis ausblenden</strong>.

In der nächsten Zeile wird zunächst das <strong>Affiliate Portal</strong> gewählt. Hier kann zwischen unseren vordefinierten Netzwerken: Amazon, affilinet und zanox sowie <mark>Sonstiges</mark> unterschieden werden. Je nach dem, welcher Punkt gewählt wird, wird in dem nächsten Feld eine entsprechende <mark>ID</mark> (z.B. ASIN bei Amazon) verlangt. Als letztes kannst du hier noch den <mark>Shop </mark>verknüpfen, damit die Produkte auch auf der Seite des Shops angezeigt werden und beim Preisvergleich das Logo ausgegeben wird.

Als letztes muss noch der Affiliate-<strong>Link</strong> angegeben werden und unser Produkt ist soweit fertig.

Gibt es dieses Produkt noch in einem anderen Shop, lässt sich ein zweiter Eintrag über den Button <mark>Eintrag hinzufügen</mark> anlegen. Hierbei wird im Frontend zusätzlich automatisch die Tabelle für den Preisvergleich angezeigt.

Die nächste Box ist der <mark>Preisvergleich</mark>. Damit du beim Anlegen mehrere Preise nicht jedes Mal alles per Hand anlegen musst (und der Importer nur für einzelne Produkte funktioniert) gibt es hier eine kleine Suchmaske, um nach einer EAN oder einem Keyword zu suchen. Nach der Suche erhältst du - wenn vorhanden - eine Liste mit passenden Artikeln aus allen Shops, die in deinem Konto bei dem jeweiligen Partnerprogramm hinterlegt sind. Jetzt kannst du einzelne Einträge über das <strong>Blitz-Icon</strong> an der rechten Seite importieren oder vorne einzelne Kästchen anhaken und anschließend alle ausgewählte Produkte importieren.

[alert style="danger"]<strong>Wichtiger Hinweis: </strong>Nach dem Importieren musst du die Seite neu laden (F5 drücken) und nicht auf “Aktualisieren”<code>(!)</code>, damit die Änderungen übernommen werden. Daher bitte vorher alle bisher getätigten Einstellungen speichern.[/alert]

<h3>Bewertungen</h3>

Wir haben zwei Varianten für die eigene Bewertungen des Produktes implementiert, die mit der eigentlichen Sternchenbewertung nichs zu tun haben, sondern sogenannte Reviewboxen darstellen.

Zum einen gibt es den <strong>Stil 0-100%</strong> bei dem die definierten Werte als Balken dargestellt werden. (siehe Demo)

Im unteren Repeaterfeld <mark>Bewertungen</mark> kannst du über den Button <mark>Eintrag hinzufügen</mark> einen neuen Wert anlegen, welcher einen <strong>Namen </strong>(Beschreibung) hat, dann natürlich den <strong>Wert</strong> (von 0 bis 100) und letztendlich noch ein Fazit bzw. einen kleinen <strong>Hinweis</strong>.

Du kannst zudem ein allgemeines Fazit des Produktes sowie das Datum, an dem du das Review erstellt hast, einfügen.

Der zweite <strong>Stil (0-x Punkte)</strong> funktioniert ähnlich wie die %-Bewertung. (siehe auch: Demo)

Hier kannst du allerdings noch einen maximalen Wert festlegen und die Darstellung austauschen. Wir nutzen hierfür die Library von Font Awesome (fontawesome.com…). Standardmäßig sind es Sterne mit vollem Stern, halbem Stern und leerem Stern.

Der Rest im unteren Repeaterfeld funktioniert genau wie bei der vorherigen Review-Box.


<h3>Weitere Informationen</h3>

Der Punkt <mark>Weitere Informationen</mark> ist ein wenig übersichtlicher. Zum einen kannst du <mark>Produkte hervorheben</mark>, diese bekommen dann in der Auflistung ein kleines Label. Den <mark>Text zum Hervorheben</mark> kannst du dann in dem nächsten Feld angeben. Gern verwendet sind solche Hinweise wie “Bestes Preis-Leistungs-Verhältnis” oder “Topseller”.

Darunter kannst du die <mark>Bewertungen</mark> sowie die <mark>Anzahl der Bewertungen ausgeben</mark>. Hieraus errechnen sich auch die Sternchen, die auf der Seite bei jedem Produkt zu sehen sind.
<strong>
Info:</strong> Beim Importieren via Amazon werden diese beiden Felder (sofern vorhanden) automatisch gefüllt.

Zudem gibt es noch das Feld <mark>Kurzbeschreibung</mark>. Dieses taucht - wenn eingestellt - in der List-Ansicht auf oder aber unter den Details auf der Produkt-Single-Page.

Solltest du die Grid-Hover-Ansicht verwenden, ist der Punkt <mark>Highlights</mark> noch interessant. Der Text den du hier festlegst, kannst du dort darstellen. Siehe: http://demo01.affiliatetheme.io/produkte-grid-hover/. Dort nutzen wir eine Listendarstellung für die USPs des Produktes.

<h3>Ähnliche Produkte</h3>

Bei den <mark>Ähnlichen Produkten</mark> kannst du manuell die Produkte festlegen, die du angezeigt haben möchtest, wenn jemand das Produkt anschaut. Die Standardwerte kannst du unter <mark>Optionen › Produkte › Single › Ähnliche Produkte</mark> festlegen und lassen sich somit bereits gut filtern, speziell, was die Einschränkung angeht.

Hierbei kannst du entweder auf der linken Seite nach etwas <strong>suchen</strong> und/oder auf der rechten Seite nach <strong>Taxonomien</strong> (also Kategorien) filtern. Anschließend erscheinen sie in der rechten Spalte. Anschließend können diese, in der rechten Spalte, auch noch per Drag’n’Drop sortiert werden.


<h3>Sidebar</h3>

Im letzten Tab hast du noch die Möglichkeit, die Inhalte eines Widgets zu definieren, zum Beispiel für eine Auflistung von Pro/Contra oder Ähnlichem.

[alert style="info"]<strong>Hinweis:</strong> Damit dieses Widget funktioniert, musst du mit Hilfe von WooSidebars eine Widgetarea erstellen, die nur bei Produkten greift und dort das entsprechende Widget “Produktinfo” hinterlegen.[/alert]

<h3>Produkteigenschaften</h3>

[alert style="info"]Dieses Thema wird auch nochmal ausführlich in diesem Blogbeitrag beschrieben.[/alert]

Für Produkte kannst du eigene Eigenschaften definieren. Wir bieten dir in diesem Punkt sehr viele Möglichkeiten. Um Eigenschaften zu definieren, öffne bitte den Menüpunkt <mark>Eigene Felder</mark>. Dort kannst du eine neue Feldgruppe anlegen. Wie du diese nennst ist egal, wir empfehlen aber eindeutige Benennung da es bei mehreren Feldgruppen schnell unübersichtlich werden kann, falls eine Feldgruppe wieder angepasst werden soll.

Auf der nachfolgenden Seite hast du die Möglichkeit die Eigenschaften anzulegen. Mit dem Button <mark>+ Feld hinzufügen</mark> erscheint ein neues Feld mit einer Eingabemaske. Folgende Felder solltest du unbedingt befüllen:
<h4>Name</h4>
Anzeigename der Eigenschaft (z.B. Megapixel)

<hr />

<h4>Feld-Name</h4>
Eindeutiger Name für die Zuordnung in der Datenbank. Achte darauf, dass diese Bezeichnung nur einmal vorkommt. Nur ein Wort ohne Leerzeichen; es sind nur Unterstriche und Bindestriche als Sonderzeichen erlaubt

<hr />

<h4>Feld-Typ</h4>
An dieser Stelle legst du fest, wie die Eigenschaft definiert wird. Du hast die Auswahl zwischen vielen verschiedenen Feldtypen - bedenke aber das nicht alle Feldtypen für die Darstellung als Eigenschaft geeignet sind. Hier ist eine Liste von Feldern, die für die Ausgabe als Eigenschaft vorformatiert sind.
<ul>
 	<li>Text einzeilig</li>
 	<li>Text mehrzeilig</li>
 	<li>Numerisch</li>
 	<li>E-Mail</li>
 	<li>URL</li>
 	<li>WYSIWG-Editor</li>
 	<li>oEmbed</li>
 	<li>Bild</li>
 	<li>Datei</li>
 	<li>Galerie</li>
 	<li>Auswahlmenü</li>
 	<li>Ja-/Nein</li>
 	<li>Beitragsobjekt</li>
 	<li>Seiten-Link</li>
 	<li>Beziehung</li>
 	<li>Taxonomie</li>
 	<li>Benutzer</li>
 	<li>Datum</li>
 	<li>Farbe</li>
</ul>
&nbsp;

Viele Felder, wie z.B. <mark>Text einzeilig</mark> und <mark>URL</mark> unterscheiden sich nur durch die Validierung im Backend. Wenn du z.B. da Feld <mark>URL</mark> nutzt, wird eine URL erwartet. Falls nicht, wird die Eigenschaft nicht gespeichert.

So kannst du z.B. den Redakteuren die Arbeit erleichtern bzw. Fehleingaben schon im Backend abfangen.

<hr />

<h4>Weitere Felder</h4>
Es gibt noch viele weitere Felder die du Ausfüllen kannst und je nach Feldtyp erscheinen ggf. weitere. Die obengenannten sind die wichtigen und reichen für ein grundlegendes Setup.

Nachdem du deine Eigenschaften definiert hast, kommt der wichtigste Schritt. Die Zuordnung zu den Produkten.

Mit dem Feld <mark>Position</mark> bestimmt du, an welcher Stelle die Felder im Backend (und somit auch im Frontend!) angezeigt werden sollen.

Die wichtigste Regel, welche nicht fehlen darf, ist die des <mark>Beitrags-Typs</mark>. Wähle als Wert immer <mark>Produkt</mark> aus. Anschließend kannst du noch auswählen, an welcher Stelle im Frontend die Eigenschaften angezeigt werden sollen. Der Wert <mark>Eigenschaften</mark> steht für die Standardansicht auf der Produktdetail-Seite sowie Übersichtsseite (z.B. Listen-Ansicht). Wenn du die Regel <mark>Ansicht</mark> nicht setzt, erscheinen die Eigenschaften auf der Produktdetailseite &amp; Überssichtsseite (z.B. Listen-Ansicht).

[alert style="danger"]<strong>ACHTUNG:</strong> Bei dem Anlegen der 2 Regeln musst du rechts auf <strong><u>UND</u></strong> klicken, nicht unten auf das <strong>ODER</strong>![/alert]

Hier auch nochmal ein Beispielbild:

<a class="lightbox" href="/wp-content/uploads/affiliatetheme/eigene-felder-regeln.jpg"><img class="alignnone size-full wp-image-3126" src="/wp-content/uploads/affiliatetheme/eigene-felder-regeln.jpg" alt="eigene-felder-regeln" width="815" height="596" /></a>

[alert style="info"]<strong>Tipp:</strong> Du kannst beispielsweise die Eigenschaften <mark>nur für bestimmte Taxonomien anzeigen lassen</mark>. Dadurch ist es möglich für verschiedene Produktarten (z.B. Drucker, Headsets, Smartphones) auch unterschiedliche Felder bereitzustellen - schaue dir einfach die Regeln im Detail ein, die Möglichkeiten sind grenzenlos![/alert]

<h3>Preisvergleich</h3>

Mit dem Preisvergleich hast du die Möglichkeit, dem Kunden mehrere Preise aus verschiedenen Shops anzuzeigen.

Basis dieses Features ist der Beitragstyp <mark>Shops</mark>. An dieser Stelle solltest du einige verschiedene Shops pflegen, um diese später im Produkt auswählen zu können. Wenn du ein Produkt bearbeitest, kannst du im Tab <mark>Allgemein</mark> die Preise pflegen, an dieser Stelle kannst du so viele Preise aus so vielen Shops hinzufügen, wie du willst. Sobald du das Produkt speicherst, wird automatisch nach dem Preis sortiert, so das der günstigste Shop oben im Vergleich angezeigt wird.
<h4>Ausgabe des Preisvergleichs</h4>
Grundsätzlich gibt es zwei Darstellungsarten für den Preisvergleich: Oberhalb der Produktbeschreibung (große Tabelle) und neben der Galerie, als Ersatz für die <mark>Preisbox</mark>. Wie die Darstellung sein soll, kannst du mit der Option <mark>Preisvergleich anzeigen</mark> vornehmen. Diese findest du ebenfalls im Tab <mark>Allgemein</mark>.

Die Ausgabe des Preisvergleichs kann global oder pro Produkt gesteuert werden. Mit der Option <mark>Preisvergleich verstecken</mark> kannst du beispielsweise die global festgelegte Anzeige für dieses Produkt überschreiben.

Wenn du den Preisvergleich z.B. in einem Fließtext (z.B. Beschreibung) platzieren möchtest, kannst du mit dem Shortcode <code>[preisvergleich]</code> arbeiten, weitere Infos findest du hier.

<hr />

<h4>Preisvergleich mit affilinet befüllen</h4>
Wenn du die affilinet Schnittstelle nutzt, kannst du den Preisvergleich auch automatisch über affilinet befüllen. Die einzige Voraussetzung: Das Produkt benötigt eine gültige <mark>EAN</mark>. Solltest du das Plugin für die affilinet Schnittstelle aktiviert haben, erscheint Produkt editieren Seite eine neue Box für den Preisvergleich. Mit einem Klick auf <code>Preisvergleich ausführen</code>, startest du die Suche nach Produkten der gleichen <mark>EAN</mark>. Das Ergebnis kannst du dann, wie auch in der Schnittstelle (Suche), mit einem Klick importieren. Wenn der Importvorgang abgeschlossen ist, solltest du das Produkt speichern und die Seite neu laden.


<hr>

## Shortcodes

Keine Programmierkenntnisse benötigt. Erfahre alles über unsere Shortcodes.

Das Theme beinhaltet einige (wichtige) sogenannte Shortcodes. Diese sind direkt über unseren neuen Shortcode Generator abrufbar. Wenn du eine Seite, einen Artikel oder ein Produkt im visuellen Editor bearbeitest, siehst du einen neuen Button “AffiliateTheme Shortcodes“.

In diesem Generator kannst du die wichtigsten und meist genutzten Shortcodes direkt erstellen lassen. Gerade der Produkt-Shortcode lässt sich so sehr einfach konfigurieren. Auch für das Column-Layout (Grid) ist der Generator sehr zu empfehlen.

&nbsp;
<h3>Media</h3>
Mit dem Mediaelement lassen sich Icons oder Bilder neben dem Text darstellen, ohne dass dieser unter dem Bild umbricht. Weitere Informationen hier.

Der Shortcode besteht aus drei Teilen. Als erstes kommt ein <mark>media</mark> um den kompletten Code herum. Dann gibt es das <mark>media_object</mark>, welches das Bild oder Icon beinhaltet und anschließend noch den <mark>media_body</mark> für den eigentlichen Inhalt. Lediglich das media_object hat Attribute.
<pre><code class="language-">&#091;media]
	&#091;media_object style=&quot;left&quot; aligned=&quot;top&quot;]&lt;img src=&quot;http://placehold.it/150x150&quot; alt=&quot;&quot; /&gt;&#091;/media_object]
	&#091;media_body]Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.&#091;/media_body]
&#091;/media]</code></pre>
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>style</td>
<td>left, right</td>
<td>left</td>
<td>Hier wird die Orientierung definiert, ob das Element links oder rechts hängt.</td>
</tr>
<tr>
<td>aligned</td>
<td>top, middle, bottom</td>
<td>-</td>
<td>Hier wird der vertikale Ausrichtung des Elements definiert.</td>
</tr>
</tbody>
</table>
<h3>Top Rated</h3>
Wenn du für deine Produkte eigene Bewertungen (siehe hier) nutzt, kannst du eine TOP-Liste (sortiert nach Bewertung) anzeigen lassen. Dazu dienst folgender Shortcode:
<pre><code class="language-">&#091;top_rated limit=&quot;&quot;]</code></pre>
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>limit</td>
<td>Zahl</td>
<td>5</td>
<td>Anzahl der anzuzeigenden Produkte.</td>
</tr>
<tr>
<td>type</td>
<td>number, procentual</td>
<td>number</td>
<td>Stil der Bewertungen</td>
</tr>
</tbody>
</table>
<h3>Tabs</h3>
Tabs müssen im Prinzip nicht großartig erklärt werden. Der Aufbau der Shortcodes ist auch relativ selbsterklärend. Zum einen muss um die eigentlichen tab-Shortcodes ein tabs-Shortcode gesetzt werden. Dieser hat die Attribute “id” und “titles”. Die ID wird benötigt, falls du mehrere Tabs auf einer Seite nutzen möchtest und dient der unverwechselbaren Zuweisung der einzelnen Tabs. Titles sind die Headlines der Tabs. Innerhalb dieses Shortcodes werden tab-Shortcodes hinterlegt. die “id” muss hier bei jedem Tab eine eigene sein und dient der Verknüpfung, damit die Titles wissen, welcher Tab aktiviert werden soll. Die “tabid” verweist auf die jeweilige ID des “tabs".
<pre><code class="language-">&#091;tabs id=&quot;1&quot; titles=&quot;Titel 1, Titel 2&quot;]
	&#091;tab id=&quot;1&quot; tid=&quot;1&quot;]Lorem ipsum dolor sit amet.&#091;/tab]
	&#091;tab id=&quot;2&quot; tid=&quot;1&quot;]Lorem ipsum dolor sit amet.&#091;/tab]
&#091;/tabs]</code></pre>
<h3>Attribute tabs</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>id</td>
<td><i>Zahl</i></td>
<td>1</td>
<td>Die Nummer des Tabs. Sollte es auf der Seite weitere Tab-Bereiche geben, benötigt der nächste dann die ID 2</td>
</tr>
<tr>
<td>titles</td>
<td><i>Text</i></td>
<td>-</td>
<td>Hier werden die Überschriften der einzelnen Reiter definiert.</td>
</tr>
</tbody>
</table>
<h3>Attribute tab</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>id</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Hier wird die ID des einzelnen Tabs definiert. Muss fortlaufend sein</td>
</tr>
<tr>
<td>tid</td>
<td><i>Zahl</i></td>
<td>1</td>
<td>Hier muss die ID aus dem tabs-Shortcode angegeben werden.</td>
</tr>
</tbody>
</table>
<h3>Accordion</h3>
Mit dem <strong>Accordion-Shortcode</strong> lassen sich auf/zuklappbare Listen erstellen. Der Aufbau der Shortcodes ist was die Logik angeht genau das gleiche wie bei den Tabs.
<pre><code class="language-">&#091;accordiongroup id=&quot;1&quot;]
	&#091;accordion title=&quot;your title here&quot; group=&quot;1&quot; active=&quot;true&quot;]your content here&#091;/accordion]
	&#091;accordion title=&quot;your second title here&quot; group=&quot;1&quot; active=&quot;&quot;]your content here&#091;/accordion]
&#091;/accordiongroup]</code></pre>
<h3>Attribute accordiongroup</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>id</td>
<td>Zahl</td>
<td>-</td>
<td>Hier wird die ID der Toggle Group definiert. Gibt es auf der Seite eine weitere Toggle-Group, benötigt diese ID 2</td>
</tr>
<tr>
<td>markup</td>
<td>Text</td>
<td>default</td>
<td>Bestimme das Schema der Ausgabe. Verwende den Wert "faq" um ein FAQ Schema (https://developers.google.com/search/docs/data-types/faqpage?hl=de) auszugeben.</td>
</tr>
</tbody>
</table>
<h3>Attribute accordion</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>title</td>
<td><i>Text</i></td>
<td>-</td>
<td>Hier wird der Name der einzelnen Accordions definiert</td>
</tr>
<tr>
<td>group</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Hier muss die ID aus dem accordiongroup-Shortcode angegeben werden.</td>
</tr>
<tr>
<td>active</td>
<td><i>true / false</i></td>
<td>false</td>
<td>Wird ein Toggle auf active=”true” gesetzt, so wird dieser direkt offen ausgegeben. Andere sind zugeklappt.</td>
</tr>
</tbody>
</table>
<h3>Produkte</h3>
Der Hauptshortcode ist <mark>produkte</mark>, mit welchem die angelegten Produkte in verschiedenen Darstellungsformen, Sortierungen, etc. ausgegeben werden können.
<h2>Code (Beispiel 1)</h2>
<pre><code class="language-">&#091;produkte layout=&quot;grid&quot; limit=&quot;10&quot; orderby=&quot;rating&quot; order=&quot;asc&quot; hersteller=&quot;canon&quot;]</code></pre>
Dieser Shortcode würde in der GRID-Ansicht insgesamt 10 Produkte ausgeben, die nach dem RATING sortiert sind. Die Reihenfolge wäre in dem Falle ASC (Ascending (zu deutsch: Aufsteigend) und die Ausgabe würde sich nur auf Produkte beziehen, die der Taxonomie (Hersteller) CANON zugeordnet wurden.
<h2>Code (Beispiel 2)</h2>
<pre><code class="language-">&#091;produkte layout=&quot;list&quot; include=&quot;123,459,789&quot; orderby=&quot;date&quot;]

Hier dein Text…

&#091;produkte layout=&quot;list&quot; exclude=&quot;123,459,789&quot; orderby=&quot;date&quot;]</code></pre>
Bei diesem Beispiel wird die “Power” dieses Shortcodes deutlich. Hier werden zunächst an zwei Stellen die Produkte in der LIST-Ansicht ausgegeben und nach dem DATE sortiert. Das Besondere sind dabei “include” und “exclude”.

Mit dem oberen Shortcode gibt die Seite nur die Produkte mit der ID 123, 456 und 789 aus. Das können zum Beispiel die "drei besten Drucker" sein.

Danach kannst du ein wenig Content ausgeben und darunter fast den gleichen Shortcode erneut einbinden, diesmal aber mit “exclude”. Das heißt, bei dieser Auflistung werden die hinterlegten IDs nicht mehr angezeigt. Somit hättest du im Prinzip oben die drei besten Produkte, danach den Inhalt und erst dann die restlichen. Dadurch kannst du die “Ads Above Fold” sehr gut minimieren. Du kannst natürlich auch oben die GRID-Ansicht wählen und unten die List-Ansicht.
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>limit</td>
<td><i>Zahl</i></td>
<td>12</td>
<td><i>Setzt das Limit, wie viele Produkte ausgegeben werden soll. Zum Beispiel für “die 10 Besten Kaffeemaschinen”</i>
Bestimmt die Anzahl der Produkte, erwartet einen numerischen Wert.</td>
</tr>
<tr>
<td>orderby</td>
<td>ID, author, title, name, date, modified, rand, comment_count, menu_order, post__in, rating, rating_count, price</td>
<td>date</td>
<td>Sortierung der Produkte. Eine Ausführliche Dokumentation befindet sich im WordPress Codex.
Zusätzlich kann nach der Bewertung sortiert werden. Hierzu bitte “rating” als Wert angeben.</td>
</tr>
<tr>
<td>order</td>
<td>diverse</td>
<td>DESC</td>
<td>Reihenfolge der Sortierung.
<i>Hier wird angegeben, wie die Sortierung erfolgen soll auf-/absteigend (zum Beispiel für “die 10 teuersten Kaffeemaschinen”)</i></td>
</tr>
<tr>
<td></td>
<td>asc</td>
<td></td>
<td>Sortiert die Produkte Aufsteigend (z =&gt; a // 1 =&gt; 999)</td>
</tr>
<tr>
<td></td>
<td>desc</td>
<td></td>
<td>Sortiert die Produkte Absteigend</td>
</tr>
<tr>
<td>include</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>IDs von Produkten die angezeigt werden sollen, kommasepariert.
<i>Hier kann eine (oder mehrere durch ein , getrennte) Produkt IDs angegeben werden. Die Liste beschränkt sich nur auf dieses Produkt. Gut geeignet für indclude=”1″ um auf der Seite nur 1 Produkte auszugeben, dann etwas Text einzubinden und …</i></td>
</tr>
<tr>
<td>exclude</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>IDs von Produkten die nicht angezeigt werden sollen, kommasepariert.
<i>… über die Funktion “exclude”, die nämlich genau anders herum funktioniert, die restliche Liste auszugeben</i></td>
</tr>
<tr>
<td>layout</td>
<td>div.</td>
<td>list</td>
<td></td>
</tr>
<tr>
<td></td>
<td>grid</td>
<td></td>
<td><i>Listet alle Produkte in einem Raster (Grid) auf. 3 nebeneinander. Bei kleineren Geräten 2 oder 1</i></td>
</tr>
<tr>
<td></td>
<td>list</td>
<td></td>
<td><i>Listet alle Produkte untereinander in einzelnen Reihen auf. Zeigt zusätzlich noch die “technischen Daten”</i></td>
</tr>
<tr>
<td></td>
<td>table-x</td>
<td></td>
<td><i>Blendet eine Vergleichstabelle ein (Produkte untereinander)</i></td>
</tr>
<tr>
<td></td>
<td>table-y</td>
<td></td>
<td><i>Blendet eine Vergleichtstabelle ein (Produkte nebeneinander)</i></td>
</tr>
<tr>
<td>detail_button</td>
<td>true, false</td>
<td>true</td>
<td>De-/Aktivieren des “Detail”-Buttons</td>
</tr>
<tr>
<td>buy_button</td>
<td>true, false</td>
<td>true</td>
<td>De-/Aktivieren des “Kaufen”-Buttons</td>
</tr>
<tr>
<td>details_fields</td>
<td>true, false</td>
<td>true</td>
<td>Produkteigenschaften anzeigen (an/aus) - gilt nur für das Layout:"List"</td>
</tr>
<tr>
<td>details_tax</td>
<td>true, false</td>
<td>true</td>
<td>Taxonomien anzeigen (an/aus) - gilt nur für das Layout:"List"</td>
</tr>
<tr>
<td>price_min</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Beschränkt die Ausgabe der Produkte, die min. X kosten</td>
</tr>
<tr>
<td>price_max</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Beschränkt die Ausgabe der Produkte, die max. X kosten</td>
</tr>
<tr>
<td>align</td>
<td>left, right, none</td>
<td>left</td>
<td>Wenn du nur ein einzelnes Produkt (z.B. limit = 1) anzeigst, kannst du bestimmen, welche Ausrichtung es zum Text hat. Das Layout:"Grid" ist hierfür Voraussetzung.</td>
</tr>
<tr>
<td>slider</td>
<td>true, false</td>
<td>false</td>
<td>Zeigt die Produkte in einem Slider an. Das Layout:"Grid" ist hierfür Voraussetzung.</td>
</tr>
<tr>
<td>interval</td>
<td>false, Zahl</td>
<td>8000</td>
<td>Geschwindigkeit des Sliders in ms, false um den automatischen Slide zu deaktivieren.</td>
</tr>
<tr>
<td>col</td>
<td><i>Zahl</i></td>
<td>3</td>
<td>Welche Größe des Grids soll geladen werden? Mögliche Eingaben: 3 (4 in einer Reihe), 4 (3 in einer Reihe). Funktioniert nur im Layout: Grid und/oder mit dem Produktslider (slider).</td>
</tr>
<tr>
<td>rating</td>
<td>true, false</td>
<td>true</td>
<td>Produktbewertung (an/aus). Funktioniert nur im Layout: Tabelle (X, Y).</td>
</tr>
<tr>
<td>taxonomie</td>
<td><i>slug</i></td>
<td>-</td>
<td>Die Ausgabe kann nach den angelegten Taxonomien gefiltert werden. Anstelle von "taxonomie" wird der festgelegte Slug z.B: "marke" angegeben. Als Wert wird der Slug der Kategorie genutzt. Als Beispiel:"canon". Somit werden alle Produkte in der Kategorie Canon ausgegeben.</td>
</tr>
<tr>
<td>review</td>
<td><i>true, false</i></td>
<td>-</td>
<td>Mit diesem Parameter kannst du für die Tabellen-Layouts (X/Y) die "Eigenen Bewertungen" als eigene Spalte anzeigen lassen.</td>
</tr>
<tr>
<td>highlight</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Sofern du das Layout: Tabelle nutzt, kannst du mit diesem Parameter einzelne oder mehrere (kommasepariert) hervorheben. Als Zahl dient die ID des Produkts.</td>
</tr>
<tr>
<td>shop</td>
<td><i>Zahl</i></td>
<td>-</td>
<td>Wenn du Produkte eines speziellen Shops anzeigen willst, nutze hierfür bitte die ID des Shops als Wert. Mehrere Werte sind nicht Möglich.</td>
</tr>
<tr>
<td>reduced</td>
<td><i>true, false</i></td>
<td>false</td>
<td>Nutze diesen Parameter mit dem Wert "true", wenn du nur Produkte anzeigen willst, welche einen alten Preis (z.B. UVP) haben.</td>
</tr>
<tr>
<td>price_compare</td>
<td><i>true, false</i></td>
<td>false</td>
<td>Nutze diesen Parameter mit dem Wert "true", wenn du einen Preisvergleich in der Tabelle-X anzeigen willst.</td>
</tr>
</tbody>
</table>
<h3>Produktvergleich</h3>
Du hast die Möglichkeit einen "kleinen" Produktvergleich via Shortcode einzubinden. So kannst du dem Besucher die Möglichkeit bieten 2 Produkte direkt miteinander zu vergleichen. Für einen Umfangreichen Produktvergleich verwende aber bitte eine eigenständige Seite mit dem entsprechenden Seiten-Template.
<pre><code class="language-">&#091;produktvergleich include=&quot;&quot; exclude=&quot;&quot;]</code></pre>
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>indclude</td>
<td>Zahl</td>
<td>-</td>
<td>Hier kann eine (oder mehrere durch ein , getrennte) Produkt IDs angegeben werden. In den Auswahlmenüs bekommt der Besucher dann nur diese Produkte zur Auswahl.</td>
</tr>
<tr>
<td>exclude</td>
<td>Zahl</td>
<td>-</td>
<td>Hier kann eine (oder mehrere durch ein , getrennte) Produkt IDs angegeben werden. In den Auswahlmenüs bekommt der Besucher diese Produkte nicht zur Auswahl.</td>
</tr>
<tr>
<td>taxonomie</td>
<td><i>slug</i></td>
<td>-</td>
<td>Die Ausgabe kann nach den angelegten Taxonomien gefiltert werden. Anstelle von "taxonomie" wird der festgelegte Slug z.B: "marke" angegeben. Als Wert wird der Slug der Kategorie genutzt. Als Beispiel:"canon". Somit werden alle Produkte in der Kategorie Canon ausgegeben.</td>
</tr>
</tbody>
</table>
<h3>Preisvergleich</h3>
<pre><code class="language-">&#091;preisvergleich id=&quot;&quot;]</code></pre>
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>id</td>
<td>Zahl</td>
<td>-</td>
<td>ID des Produktes von welchem der Preisvergleich gezogen werden soll.
Wenn du diesen Shortcode auf einer Produktdetailseite verwendest, ist der Parameter ID nicht notwendig, es werden die Informationen des aktuellen Produktes gezogen.</td>
</tr>
</tbody>
</table>
<h3>Blogposts</h3>
Mit diesem Shortcode hast du die Möglichkeit eine bestimmte Anzahl von Beiträgen aus deinem Blog auf deiner Seite auszugeben.
<pre><code class="language-">&#091;blogposts orderby=&quot;date&quot; order=&quot;DESC&quot; limit=&quot;4&quot; layout=&quot;small&quot;]</code></pre>
<h3>Attribute blogposts</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>orderby</td>
<td>ID, author, title, name, date, modified, rand, comment_count, menu_order</td>
<td>date</td>
<td>Sortierung der Beiträge. Eine Ausführliche Dokumentation befindet sich im WordPress Codex.</td>
</tr>
<tr>
<td>order</td>
<td>diverse</td>
<td>DESC</td>
<td>Reihenfolge der Sortierung.
<i>Hier wird angegeben, wie die Sortierung erfolgen soll auf-/absteigend</i></td>
</tr>
<tr>
<td></td>
<td>asc</td>
<td></td>
<td>Sortiert die Beiträge Aufsteigend (z =&gt; a // 1 =&gt; 999)</td>
</tr>
<tr>
<td></td>
<td>desc</td>
<td></td>
<td>Sortiert die Beiträge Absteigend</td>
</tr>
<tr>
<td>limit</td>
<td><i>Zahl</i></td>
<td>4</td>
<td>Setzt das Limit, wie viele Beiträge ausgegeben werden soll.</td>
</tr>
<tr>
<td>layout</td>
<td>diverse</td>
<td>small</td>
<td>Darstellung der Beiträge</td>
</tr>
<tr>
<td></td>
<td>small</td>
<td></td>
<td>Darstellung der Beiträge als Thumbnail-Liste (Links Artikelbild / rechts Meta + Auszug)</td>
</tr>
<tr>
<td></td>
<td>large</td>
<td></td>
<td>Großes Artikelbild über die volle Breite, die Inhalte stehen darunter.</td>
</tr>
<tr>
<td></td>
<td>list</td>
<td></td>
<td>Einfache Liste</td>
</tr>
<tr>
<td>category_name</td>
<td>diverse</td>
<td></td>
<td>Name der gewünschten Kategorie
<i>Wenn Beiträge einer bestimmten Kategorie erscheinen sollen, kann diese hier angegeben werden. Bitte den Slug der Kategorie angeben.</i></td>
</tr>
<tr>
<td>include</td>
<td><i>Zahl</i></td>
<td></td>
<td>IDs von Beiträgen die angezeigt werden sollen, kommasepariert.
<i>Hier kann eine (oder mehrere durch ein , getrennte) Beitrags ID angegeben werden. Die Liste beschränkt sich nur auf diesen Beitrag. Gut geeignet für indclude="1" um auf der Seite nur 1 Beiträge auszugeben, dann etwas Text einzubinden und …</i></td>
</tr>
<tr>
<td>exclude</td>
<td><i>Zahl</i></td>
<td></td>
<td>IDs von Beiträgen die nicht angezeigt werden sollen, kommasepariert.
<i>… über die Funktion "exclude", die nämlich genau anders herum funktioniert, die restliche Liste auszugeben</i></td>
</tr>
</tbody>
</table>
Weitere Parameter sind hier zu finden.
<h3>Responsive Content</h3>
Unser Responsive Content Shortcode bietet dir die Möglichkeit, Inhalte teilweise nur für bestimmte Endgeräte anzuzeigen. So können etwas Beschreibungstexte auf dem Smartphone zusammengefasst ausgegeben werden, um die Seite nicht zu lang erscheinen zu lassen.

Responsive Content ist gerade in aller Munde und je nach Projekt sollte man diesen Punkt definitiv nicht vernachlässigen. Gerade im Modebereich ist die Zahl der Mobilen User mittlerweile über dem der Desktop-Anwender und wenn du dann einen 2.000 Wörter Artikel zum Thema "rote Damen Pumps" auf deiner Seite hast, wird es einen Benutzer sehr schnell vergraulen. Daher haben wir uns etwas einfallen lassen: Zwei Shortcodes zum Anzeigen und Verstecken von Inhalten je nach Browserauflösung.
<h2>hidden-Shortcode</h2>
<pre><code class="language-">&#091;hidden screen=&quot;xs&quot;]Dieser Text wird nur bei einem Smartphone nicht angezeigt!&#091;/hidden]

&#091;hidden screen=&quot;lg&quot;]Dieser Text wird nur bei einem großen Desktop nicht angezeigt!&#091;/hidden]</code></pre>
<h4>Attribute</h4>
Für alle verfügbaren Klassen schaue bitte unter holdirbootstrap.de/css/#responsive-utilities
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>screen</td>
<td>xs</td>
<td>Wird auf allen Geräten ausgeblendet, die via Prefix definiert sind. (xs, sm, md, lg)</td>
</tr>
<tr>
<td>display</td>
<td>block, inline, inline-block</td>
<td>siehe: hier</td>
</tr>
</tbody>
</table>
<h2>visible-Shortcode</h2>
<pre><code class="language-">&#091;visible screen=&quot;xs&quot;]Dieser Text wird nur bei einem Smartphone angezeigt!&#091;/visible]

&#091;visible screen=&quot;lg&quot;]Dieser Text wird nur bei einem großen Desktop angezeigt!&#091;/visible]</code></pre>
<h4>Attribute</h4>
Für alle verfügbaren Klassen schaue bitte unter holdirbootstrap.de/css/#responsive-utilities
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>screen</td>
<td>xs</td>
<td>Wird auf allen Geräten angezeigt, die via Prefix definiert sind. (xs, sm, md, lg)</td>
</tr>
</tbody>
</table>
<h3>Grid</h3>
Das Gridsystem hatten wir bereits oben kurz angesprochen. Es wird hier noch einmal ausführlich erklärt. Es gibt auch eine deutsche Übersetzung der Bootstrap-Seite unter http://holdirbootstrap.de/css/#grid.

Bei Fragen kannst du natürlich gerne unser Supportforum nutzen und bei Bedarf werden wir diesen Punkt ebenfalls erweitern.

Innerhalb einer Seite oder eines Beitrags kannst du dieses Gridsystem über einen Shortcode nutzen um eventuell zwei Textbereiche nebeneinander darzustellen.
<h2>Gridoptionen</h2>
Bevor wir mit dem eigentlichen Shortcode anfangen, hier noch mal eine kleiner Erklärung des Gridsystems.
<table class="table table-bordered table-striped js-options-table">
<thead>
<tr>
<th></th>
<th><strong>Extra-kleine Geräte
Smartphones
(&lt;768px)</strong></th>
<th><strong>Kleine Geräte
Tablets
(≥768px)</strong></th>
<th><strong>Mittlere Geräte
Desktop-PCs
(≥992px)</strong></th>
<th><strong>Große Geräte
Desktop-PCs
(≥1200px)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Raster-Verhalten</strong></td>
<td>Durchgehend horizontal</td>
<td colspan="3">Zuerst minimiert, über Umbruchpunkten horizontal</td>
</tr>
<tr>
<td><strong>Container-Breite</strong></td>
<td>Keine (auto)</td>
<td>750px</td>
<td>970px</td>
<td>1170px</td>
</tr>
<tr>
<td><strong>Klassen-Präfix</strong></td>
<td><code>.col-xs-</code></td>
<td><code>.col-sm-</code></td>
<td><code>.col-md-</code></td>
<td><code>.col-lg-</code></td>
</tr>
<tr>
<td><strong>Spaltenanzahl</strong></td>
<td style="text-align: center;" colspan="4">12</td>
</tr>
<tr>
<td><strong>Spaltenbreite</strong></td>
<td>auto</td>
<td>~62px</td>
<td>~81px</td>
<td>~97px</td>
</tr>
<tr>
<td><strong>Abstandsbreite</strong></td>
<td style="text-align: center;" colspan="4">30px (15px auf jeder Seite einer Spalte)</td>
</tr>
<tr>
<td><strong>Verschachtelbar</strong></td>
<td style="text-align: center;" colspan="4">ja</td>
</tr>
<tr>
<td><strong>Abrückung</strong></td>
<td style="text-align: center;" colspan="4">ja</td>
</tr>
<tr>
<td><strong>Spaltenumordnung</strong></td>
<td style="text-align: center;" colspan="4">ja</td>
</tr>
</tbody>
</table>
<b>Hinweis</b>: In unserem Beispiel arbeiten wir mit dem prefix “col-sm-3”. Natürlich muss dieser Wert je nach gewünschter Größe angepasst werden.
<pre><code class="language-">&#091;row]
	&#091;col class=&quot;col-sm-3&quot;]Die erste Spalte hat eine Breite von 25%&#091;/col]
	&#091;col class=&quot;col-sm-3&quot;]Die zweite Spalte hat ebenfalls eine Breite von 25%&#091;/col]
	&#091;col class=&quot;col-sm-6&quot;]Die dritte Spalte hat eine Breite von 50%&#091;/col]
&#091;/row]</code></pre>
<b>WICHTIG</b>: Um die Auflistung der einzelnen col-Tags gehört immer ein [row]-Shortcode
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>class</td>
<td>col-sm-3</td>
<td>Über diesen Wert lässt sich die Breite des Containers definieren.</td>
</tr>
<tr>
<td></td>
<td>col-sm-offset-3</td>
<td>Über das Prefix offset können Abstände definiert werden. Mit col-sm-offset-3 fängt dieser Container z.B. erst nach der 3. Spalte an.</td>
</tr>
<tr>
<td></td>
<td>col-sm-push-3</td>
<td rowspan="2">Mit Hilfe von push und pull können Spalten nach links/rechts gerückt bzw. umgeordnet werden. Somit kann man zum Beispie die Sidebar am Desktop links zeigen und am Smartphone dennoch nach dem Content (also quasi rechts) laden.</td>
</tr>
<tr>
<td></td>
<td>col-sm-pull-3</td>
</tr>
</tbody>
</table>
Jegliche Klassen können komplett individuell gemischt werden.
<h3>ACF Felder</h3>
Du kannst deine festgelegten Produkteigenschaften und Felder wie Preis, ASIN etc. per Shortcode ansprechen. Das geht nicht nur auf der eigentlichen Produktseite, sondern auf JEDER Seite.

Wenn du Eigenschaften auf einer anderen Seite abrufst, musst du dem Shortcode noch die Produkt ID übergeben.
<pre><code class="language-">&#091;acf field=&quot;product_shops_0_price&quot; post_id=&quot;123&quot;]</code></pre>
<h3>Infobox</h3>
Wenn du auf deinen Produktseiten lange Texte hast und die Preis/Infobox auch zwischendrin anzeigen willst, kannst du das mit dem Shortcode <mark>infobox</mark> tun.
<pre><code class="language-">&#091;infobox]</code></pre>
<h3><b>Attribute</b></h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>id</td>
<td>Zahl</td>
<td>-</td>
<td>ID des Produktes von welchem der Preisvergleich gezogen werden soll.
Wenn du diesen Shortcode auf einer Produktdetailseite verwendest, ist der Parameter ID nicht notwendig, es werden die Informationen des aktuellen Produktes gezogen.</td>
</tr>
</tbody>
</table>
<h3>Alerts</h3>
Alerts sind farbliche Boxen, in denen du etwas Besonderes, wie etwa eine Information oder einen Warnhinweis hervorheben kannst. Weitere Infos dazu findest du hier.
<pre><code class="language-">&#091;alert style=&quot;success&quot;]Lorem ipsum dolor[/alert]
</code></pre>
<h3>Attribute</h3>
<table class="table table-bordered table-striped js-options-table">
<tbody>
<tr>
<td>Name</td>
<td>Inhalt</td>
<td>Standardwert</td>
<td>Bedeutung</td>
</tr>
<tr>
<td>style</td>
<td>success, info, warning, danger</td>
<td>info</td>
<td>ändert die Farbe der Hinweisbox</td>
</tr>
</tbody>
</table>

<hr>

## Widgets

Neben den WordPress Widgets haben wir auch einige eigene entwickelt.

Auch, was die Widgets angeht, haben wir uns ein paar Dinge einfallen lassen. Es folgt ein kleiner Überblick: Neben den unten genannten Widgets sind von Haus aus (natürlich optisch angepasst) noch die Standard-WordPress-Widgets verfügbar, wie etwa Anzeige der Kategorien, letzte Kommentare, neueste Beiträge etc.

&nbsp;

<h3>Einträge einer Taxonomie</h3>

Hier kannst du in der Sidebar alle deine Einträge zu einer Taxonomie (Kategorie) ausgeben. Wenn du zum Beispiel eine Seite zu Thema "Drucker" hast und dort die Taxonomie “Hersteller” anlegst, wird dein Seitenmenü so ähnlich wie hier im Bild aussehen.

Folgende Optionen bietet dieses Widget:
<h2>Zeige Beitragszähler</h2>
Wenn du diese Option aktivierst, wird neben dem Eintrag ein Zähler (Counter) der enthaltenen Produkte angezeigt.
<h2>Zeige Hierarchie</h2>
Solltest du deine Taxonomien/Kategorien in einer Hierarchie angeordnet haben, kannst du diese mit dieser Option darstellen lassen.
<h2>Scrollbares Widget</h2>
Wenn du viele Einträge hast, beispielsweise 20 Stück und deine Liste dadurch sehr lang wird, kannst du auch ein <mark>Scrollbares Widget</mark> nehmen. Mit dieser Option wird das Widget auf eine bestimmte Höhe begrenzt und der User bekommt einen Scrollbalken, um alle Einträge zu sehen.

<h3>Social Media</h3>

Mit diesem Widget kannst du Links zu deinen Social Media Portalen erstellen. Es gibt folgende vordefinierte Netzwerke:
<ul>
 	<li>Facebook</li>
 	<li>Twitter</li>
 	<li>Google Plus</li>
 	<li>YouTube</li>
 	<li>Xing</li>
 	<li>LinkedIn</li>
 	<li>Pinterest</li>
 	<li>Instagram</li>
 	<li>WhatsApp</li>
 	<li>Twitch</li>
 	<li>Skype</li>
 	<li>Tumblr</li>
 	<li>RSS</li>
</ul>
Sobald du das Feld mit der URL befüllt hast, wird das Netzwerk mit vordefinierten Icon angezeigt.

<h3>Auswahl von Produkten</h3>

Mit diesem Widget kannst du relativ schnell eine kleine Auswahl mehrere Produkte darstellen, die in dem Widget ausgegeben werden und zu der jeweiligen Unterseite des Produkts verlinken.

Zusätzlich gibt es bei dem Widget noch weitere Optionen.
<h4>Produkte manuell zuweisen</h4>
Wenn dieser Haken aktiviert wurde, erscheint ein Beziehungsfeld um die gewünschten Produkte manuell auszuwählen.
<h4>Produkbild anzeigen</h4>
Produktbild ausgeben (an/aus).
<h4>Bewertung anzeigen</h4>
Bewertung ausgeben (an/aus).
<h4>Direkt auf den Shop verlinken</h4>
Mit dieser Option verlinken alle Links (Bild, Text, Button) automatisch auf den Ziel-Shop.

<h3>Filter</h3>

Dieses Widget gibt einen Filter aus, mit dem deine Besucher Produkten nach bestimmten Kriterien filtern können.

Folgende Optionen bietet dieses Widget:
<h4>Preis</h4>
Mit dieser Option bekommt der Benutzer die Möglichkeit die Produkte nach einer Preis-Range zu filtern. Es wird automatisch der maximale Preis durch das teuerste Produkt ermittelt.
<h4>Überschrift Preis</h4>
Mit diesem Feld kannst du die Standard-Überschrift <mark>Preis</mark> beliebig anpassen. Du kannst z.B. die Währung mit einbringen: <mark>Preis in EUR</mark>.
<h4>Bewertung</h4>
Gibt dem Benutzer die Möglichkeit anhand der Bewertung zu filtern (Dropdown).
<h4>Überschrift Bewertung</h4>
Mit diesem Feld kannst du die Standard-Überschrift <mark>Bewertung</mark> beliebig anpassen.
<h4>Taxonomien</h4>
Wähle Taxonomien an die dem Benutzer zur Verfügun stehen sollen. Die Taxonomien werden als Dropdown angezeigt. Mehrfachauswahl ist Möglich!
<h4>Verfügbare Felder</h4>
Sofern du über <mark>Eigene Felder</mark> Produkteigenschaften definiert hast, kannst du diese hier auswählen.
[alert style="warning"]<strong>Wichtiger Hinweis:</strong> Es werden nur Felder des Typs: Nummer, Ja/Nein oder Auswahlfeld angezeigt.[/alert]

<h3>Produktempfehlung</h3>

Mit diesem Widget kannst du ein bestimmtes Produkt auswählen, das in der Sidebar angezeigt wird. Wenn du zum Beispiel ein Ratgeber-Portal zum Thema "Blähungen" hast und du hast dann die Unterseite “Was hilft gegen Blähungen?”, werden hierfür oftmals “Flohsamenschalen” empfohlen. Nun brauchst du bei so einem Beispiel natürlich keine 10 Produkte ausgeben, sondern kannst einfach das Widget in die Sidebar ziehen, wählst dein Produkt (z.B. Golden Peanut Premium Flohsamenschalen (1000 g Beutel)) aus und es wird dort angezeigt, direkt mit dem Link zu Amazon etc..

Dieses Widget bietet folgende Optionen:
<h4>Bewertung anzeigen</h4>
Bewertung ausgeben (an/aus).
<h4>Thumbnail verlinken</h4>
Das Produktbild wird verlinkt. Das Ziel wird in der nächsten Option definiert.
<h4>Ziel des Links</h4>
Ziel des Links auf dem Thumbnail. (Produktseite / Shop)
<h4>Preis anzeigen</h4>
Zeigt den Produktpreis an
<h4>Details-Button anzeigen</h4>
Ausgabe des <mark>Details</mark>-Button. (Verlinkung auf die Produktseite)
<h4>Kaufen-Button anzeigen</h4>
Ausgabe des <mark>Kaufen</mark>-Button. (Verlinkung auf den Shop)

<h3>Produktinfo</h3>

Zeigt den Info-Text der auf Produktebene festgelegt wird.

<h3>Shopinfo</h3>

Zeigt den Info-Text der auf Shopebene festgelegt wird.


<hr>

## Extensions

Da wir das Theme minimal halten, werden einige Funktionen über Extensions geliefert

<h3>WP All Import Addon</h3>

Folgt ...

<h3>Amazon Warenkorb</h3>

Folgt ...

<h3>Product Floating Bar</h3>
Folgt ...


<hr>

## Schnittstellen

Frische Daten durch automatisierte Prozesse und verschiedene Schnittstellen.

<strong>Wichtiger Hinweis:</strong> Um die Schnittstellen nutzen zu können, ist die PHP-Einstellungen <mark>allow_url_fopen</mark> sowie das Modul <mark>cURL</mark> wichtig. Ohne diese Einstellungen funktioniert die API nicht zu 100 Prozent.

Das Affiliate Theme bietet durch Erweiterungen die Möglichkeit, Produkte über Schnittstellen zu importieren. Wir sind bemüht, stetig neue Schnittstellen einzuführen. Da nicht jede Seite auch jede Schnittstelle benötigt, haben wir uns dazu entschieden, die Schnittstellen nicht direkt in das Theme einzubinden sondern als externe Plugins anzubieten. So kann jeder entscheiden, welche Schnittstellen aktiviert werden soll und welche nicht. Zudem ist es dadurch einfacher, kleinere Updates, Verbesserungen oder Fixes nur für bestimmte Schnittstellen zu verteilen.

Aktivierte Schnittstellen findest du im Backend direkt unter <mark>Import</mark>.

&nbsp;
<h3>TradeTracker</h3>
Mit dieser Schnittstelle stehen dir viele TradeTracker Partnerprogramme zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu TradeTracker herstellen zu können.
<h4>Kunden ID &amp; Passphrase</h4>
Zunächst musst du dir einen <a href="https://tradetracker.com/de/" target="_blank" rel="noopener">TradeTracker</a> Account erstellen. Wenn du im Dashboard eingeloggt bist, klicke auf "<strong>Werbemittel</strong>" &gt; "<strong>Webservice</strong>". Auf der rechten Seite unter dem Reiter "<strong>Zugang</strong>" befindet sich die Kunden ID und die Passphrase. Wenn die Passphrase noch nicht angezeigt wird, kann diese dort generiert werden. Kopiere die Kunden ID und die Passphase und füge diese in der TradeTracker Schnittstelle unter Einstellungen ein.
<h4>Währung</h4>
Bitte lege fest mit welcher Währung die Suche ausgeführt werden soll. Es stehen dir alle Währungen zur Verfügung welche in der API von TradeTracker übergeben werden können.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren, um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von TradeTracker übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des Kaufen-Buttons für alle TradeTracker Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von TradeTracker gibt es hier aber eine Besonderheit: Da Produkte theoretisch aus verschiedenen Shops / Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>Rakuten</h3>
Mit dieser Schnittstelle stehen dir viele Rakuten Partnerprogramme zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu Rakuten herstellen zu können.
<h4>API Schlüssel &amp; Katalog</h4>
Zunächst musst du dir einen <a href="https://www.popshops.com/dashboard#/" target="_blank" rel="noopener">Rakuten (popshops)</a> Account erstellen. Wenn du im Dashboard eingeloggt bist, klicke auf "<strong>API</strong>". Auf dieser Seite kannst du deine Kataloge erstellen/verwalten. Entweder nimmst du den "All Merchants" Katalog oder erstellst dir einen eigenen. Wenn du einen Katalog bearbeitest hast du auf der linken Seite den "<strong>Catalog key</strong>" und "<strong>Account key</strong>". Die beiden Keys kopierst du und fügst diese unter Einstellungen entsprechend (Account key =&gt; API Schlüssel, Catalog key =&gt;Katalog) ein.
<h4>Währung</h4>
Bitte lege fest mit welcher Währung die Suche ausgeführt werden soll. Es stehen dir alle Währungen zur Verfügung welche in der API von Rakuten übergeben werden können.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren, um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von Rakuten übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des Kaufen-Buttons für alle Rakuten Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von Rakuten gibt es hier aber eine Besonderheit: Da Produkte theoretisch aus verschiedenen Shops / Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>Yadore</h3>
Was muss der Publisher machen, um die Yadore Schnittstelle nutzen zu können?
<h4>1. Anmeldung</h4>
Zunächst musst du dich über yadore.com/anmelden anmelden und dort deine Daten eintragen. Optimal wäre es, dass du direkt deine Webseite mit angibst, welche du später bewerben willst. Das steigert die Chancen, dass du für das Netzwerk freigeschaltet wirst, da Yadore bereits vorab sieht, was du mit den Daten vorhast. Denn nicht jeder Webmaster wird für Yadore automatisch akzeptiert.
<h4>2. Manuelle Überprüfung</h4>
Nun wird sich Yadore deine "Bewerbung" entsprechend anschauen und sich, sofern es Fragen gibt, in kürzester Zeit bei dir, über die hinterlegte E-Mail Adresse melden. Sofern Yadore mit deiner Seite zufrieden ist und es nichts zu bemängeln gibt, wirst du als Publisher angelegt und bekommst einen API Key, den du wie von den anderen Schnittstellen gewohnt, in deinem WordPress Backend eintragen musst um eine Verbindung aufzubauen.
<h4>3. Das Interface</h4>
Es besteht zudem die Möglichkeit, dass du Zugriff auf das Interface von Yadore bekommst. Hierzu musst du dich nur kurz bei ihnen melden und danach fragen.
<h4>4. Click Fraud</h4>
Da hier auf CPC bezahlt wird, wird Click Fraud sehr ernst genommen und hart bestraft. Also bitte verhaltet euch fair und lasst eure User klicken und klickt nicht selbst.

That's all! Happy conversion :)
<h3>Custom CSV Feeds</h3>
<h4>Einen Feed anlegen</h4>
Das Anlegen eines Feeds ist für jedes Partnerprogramm / Netzwerk identisch. Aus diesem Grund sparen wir uns die Erklärung bei den einzelnen Netzwerken (unten) und fassen es hier mal zusammen. Wie du an die CSV Dateien der Shops kommst, erfährst du weiter unten, separat für jedes Netzwerk / jeden Shop.

Zunächst musst du dir unser Plugin installieren. Sofern du eine aktive Lizenz hast, findest du es in deinem Dashboard. Ansonsten kannst du deine Lizenz erneuern und es direkt nutzen.

Im Backend deiner Webseite findest du nun einen Eintrag namens "Import / Custom CSV".

Die meisten der Tabs kennst du bereits aus anderen Schnittstellen, dennoch möchten wir hier auf jeden einmal kurz eingehen.

<strong>Settings:</strong> Über die Einstellungen kannst du z.B. steuern:
<ul>
 	<li>ob importierte Produkte direkt veröffentlicht werden sollen</li>
 	<li>ob du eine (Kurz-)Beschreibung mit importieren möchtest</li>
 	<li>welche Daten automatisch aktualisiert werden sollen</li>
</ul>
<strong>Feeds:</strong> Das Herzstück des neuen Systems sind die Feeds. Über den "Feed hinzufügen"-Button kannst du neue CSV Dateien hinterlegen. Beim Klick bekommst du ein Popup mit 3 simplen Abfragen.
<ol>
 	<li><strong>Name:</strong> Der Name ist für die Suche wichtig. Bitte gib also nicht "testfeed_NEU123" an, sondern wenn du dir z.B. alle Nike-Produkte aus dem Otto-Shop in ein CSV Datei gepackt hast, am besten "otto.de - Nike" oder wenn es der komplette Feed ist, nur "otto.de". Jedoch ist die Benennung für die Funktion nicht relevant.</li>
 	<li><strong>Importer Template:</strong> Hier musst du auswählen, aus welchem Shop / Netzwerk deine CSV Datei kommt, damit wir die Felder / Spalten richtig zuordnen können. Wir werden diese Liste im Laufe der Zeit erweitern. Wünsche gerne in unserem Forum äußern.</li>
 	<li><strong>Feed-URL:</strong> Hier wird der Link zur CSV Datei hinterlegt, welche sich deine Seite täglich zieht. Wo man die CSV Datei der einzelnen Shops findet, kannst du weiter unten lesen.</li>
</ol>
In einer tabellarischen Auflistung findest du unten deine bisher angelegten Feeds, mit einigen Informationen, wie der Produktanzahl, dem Import-Status, etc. Über die Icons an der rechten Seite kannst du einen einzelnen Feed manuell erneuern, bearbeiten oder löschen.

<strong>Search:</strong> Die Suche funktioniert wie in allen anderen APIs. Einfach deinen Suchbegriff eingeben, den Feed auswählen, welchen du durchsuchen möchtest und optional an der rechten Seite noch ein paar Filtermöglichkeiten einstellen. Anschließend kannst du die Produkte aus der unten erscheinenden Tabelle importieren.

<strong>API-Log:</strong> In diesem Tab findest du eine Übersicht der Systemmeldungen, was den Cronjob angeht.

<strong>Buttons:</strong> Hier lässt sich der Name der einzelnen Buttons in der kurzen (Grid, Table) und langen (List, Single) Variante angeben. Über den Platzhalter %s kannst du den Shopnamen ausgeben um deinem Button z.B. die Beschriftung "<em>jetzt bei endcore.com kaufen</em>" zu geben.

<strong>Help:</strong> Wie üblich findest du hier weitere Infos zur Dokumentation auf unserer Seite.

<hr />

<h4>Anleitung für AWIN</h4>
AWIN ist nach dem Zusammenschluss von zanox und affilinet das größte deutsche Affiliate-Netzwerk und bietet dir somit eine Vielzahl an Shops an. Da es bis dato noch keinen Webfeed (API) gibt, wie es früher bei beiden Netzwerken der Fall war, und AWIN hier wohl auch nichts dran ändern möchte, greifen wir ab sofort auf die Lösung der Verarbeitung von CSV Dateien zurück. Wie du dir eine CSV generierst, erklären wir dir nun.

<strong>Schritt 1:</strong> Zunächst musst du dich mit deinem Partneraccount in das Backend von AWIN einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://ui.awin.com/publisher-signup/de/step1?utm_source=awin.com&amp;utm_medium=cta&amp;utm_campaign=sign-up" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Navigiere zu "Tools &gt; Create-a-Feed". (Du hast diesen Punkt nicht? Dann hast du noch keinen aktiven Advertiser mit entsprechenden Daten für Feeds.)

<strong>Schritt 3:</strong> Im ersten Schritt musst du die gewünschten Daten auswählen (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-08-ccsv-awin-01.png">Screenshot</a>). Du hast die Möglichkeit deinen Feed nach Kategorie, Advertiser und Marken zu filtern. Du solltest deine Feeds so gut wie möglich filtern, um die Datenmenge gering zu halten. Je kleiner der Feed ist, desto schneller kann dieser auch verarbeitet werden.

<strong>Schritt 4:</strong> Im nächsten Schritt hast du noch diverse Optionen für den Inhalt des Feeds. Wir empfehlen zusätzlich zu den Standard-Einstellungen einen Haken bei "EAN" (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-08-awin-02.png">Screenshot</a>) zu setzen. Optional kannst du noch das Feld "large_image" unter "Bilder" mit anhaken, so kannst du sichergehen das du für alle Produkte auch Bilder bekommst. Seit Version 1.4.6 kannst du zusätzlich das Feld "product_price_old" nutzen um einen alten Preis (z.B. UVP) zu erhalten. Bei "Eigenschaften des Datenfeed" bitte folgende Einstellungen vornehmen: (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-08-awin-03.png">Screenshot</a>)
<ul>
 	<li>Format des Datenfeeds: CSV</li>
 	<li>Feldtrennzeichen: , (Komma)</li>
 	<li>Komprimierungstyp: zip</li>
</ul>
<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "AWIN" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für MediaMarkt</h4>
Nach dem MediaMarkt (und Saturn) lange Zeit bei affilinet und Zanox gelistet waren, scheint es so, als wäre der Merge der beiden Netzwerke nicht das, was sich die Media-Saturn-Holding für ihre Zukunft vorstellt. Daher gibt es seit kurzem ein eigenes Partnerprogramm für die bekannten Elektronik-Shops.

<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a class="lightbox-text" href="https://pvn.mediamarkt.de/">Backend</a> von MediaMarkt einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://pvn.mediamarkt.de/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke anschließend auf "Kampagnen &gt; <a class="lightbox-text" href="https://pvn.mediamarkt.de/campaigns-productdata.do">Produktdaten</a>". Wähle auf der linken Seite den gewünschten Feed aus.

<strong>Schritt 3:</strong> Du kannst jetzt im unteren Bereich (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png">Screenshot</a>) den Feed noch weiter filtern, z.B. nach einem Keyword (z.B. Fernseher) oder nach einem Hersteller (z.B. Apple). Du kannst ein <strong>*</strong> (Sternchen) als Wildcard nutzen.

<strong>Schritt 4:</strong> Solltest du einen Filter gesetzt haben, kopiere bitte die CSV-Format URL aus dem unteren Textfeld unter dem Reiter "Gefilterte Feed-Links" (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-02.png">Screenshot</a>). Ansonsten kopiere bitte die CSV-Format URL aus dem oberen Bereich "Standard Feed-Links" (<a href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png" target="_blank" rel="noopener noreferrer">Screenshot</a>)

<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "MediaMarkt" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für Saturn</h4>
Zu Saturn muss man nicht viel Weiteres erklären. Unterm Strich ist es dasselbe System wie bei MediaMarkt nur in <del>grün</del> ääh orange.

<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a class="lightbox-text" href="https://pvn.saturn.de/">Backend</a> von Saturn einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://pvn.saturn.de/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke anschließend auf "Kampagnen &gt; <a class="lightbox-text" href="https://pvn.saturn.de/campaigns-productdata.do">Produktdaten</a>". Wähle auf der linken Seite den gewünschten Feed aus.

<strong>Schritt 3:</strong> Du kannst jetzt im unteren Bereich (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png">Screenshot</a>) den Feed noch weiter filtern, z.B. nach einem Keyword (z.B. Fernseher) oder nach einem Hersteller (z.B. Apple). Du kannst ein <strong>*</strong> (Sternchen) als Wildcard nutzen.

<strong>Schritt 4:</strong> Solltest du einen Filter gesetzt haben, kopiere bitte die CSV-Format URL aus dem unteren Textfeld unter dem Reiter "Gefilterte Feed-Links" (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-02.png">Screenshot</a>). Ansonsten kopiere bitte die CSV-Format URL aus dem oberen Bereich "Standard Feed-Links" (<a href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png" target="_blank" rel="noopener noreferrer">Screenshot</a>)

<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "Saturn" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für Webgains</h4>
Auch bei Webgains haben wir (und viele unserer User) lange gebettelt, dass sie doch bitte eine anständige API bereitstellen sollen. Leider ohne Erfolg. So what, mit dem Custom CSV Importer kannst du nun relativ einfach deine CSV Feeds von Webgains selbst erstellen und somit Produkte aus allen dort hinterlegten Shops in dein Affiliate-Projekt integrieren.

<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a href="https://www.webgains.de/front/user/login" target="_blank" rel="noopener noreferrer">Backend</a> von Webgains einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://www.webgains.de/front/user/signup/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke bitte anschließend auf "Werbemittel &gt; Einen Produktfeed erstellen". Wähle die gewünschten Programme aus, dessen Daten du beziehen möchtest.

<strong>Schritt 3:</strong> Im Schritt "Kategorienauswahl" kannst du die Daten nach Kategorien filtern. Wir empfehlen den Feed so "klein" wie Möglich zu halten - da viele Webspaces mit großen Datenmengen Probleme haben könnten. (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-webgains-01.png">Screenshot</a>)

<strong>Schritt 4:</strong> Im Schritt "Formatierungsoptionen" kannst du die Spalten der CSV-Datei bearbeiten. Wir empfehlen hier die Standardeinstellung. (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-webgains-02.png">Screenshot</a>)

<strong>Schritt 5:</strong> Im letzten Schritt "Downloadmöglichkeiten" lässt du die Einstellungen auf Standard (CSV-Trennzeichen: "Komma", Komprimierung: "keine") und kopierst die URL im unteren Textfeld "von einer URL herunterladen". (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-webgains-03.png">Screenshot</a>)

<strong>Schritt 6:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "Webgains" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für Otto</h4>
Auch Otto hat affilinet bzw. nun AWIN den Rücken gekehrt und sein eigenes, internes Partnerprogramm an den Start gebracht. Um den Datenbestand von Otto in dein Affiliate-Projekt zu bringen, braucht es mit unserem neuen CSV Importer nur wenige Klicks. Das Dashboard ähnelt dem von MediaMarkt und Saturn.

<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a href="https://partnerprogramm.otto.de/" target="_blank" rel="noopener noreferrer">Backend</a> von Otto einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://partnerprogramm.otto.de/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke anschließend auf "Kampagnen &gt; <a class="lightbox-text" href="https://partnerprogramm.otto.de/campaigns-productdata.do">Produktdaten</a>". Wähle auf der linken Seite den gewünschten Feed aus.

<strong>Schritt 3:</strong> Du kannst jetzt im unteren Bereich (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png">Screenshot</a>) den Feed noch weiter filtern, z.B. nach einem Keyword (z.B. Fernseher) oder nach einem Hersteller (z.B. Apple). Du kannst ein <strong>*</strong> (Sternchen) als Wildcard nutzen.

<strong>Schritt 4:</strong> Solltest du einen Filter gesetzt haben, kopiere bitte die CSV-Format URL aus dem unteren Textfeld unter dem Reiter "Gefilterte Feed-Links" (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-02.png">Screenshot</a>). Ansonsten kopiere bitte die CSV-Format URL aus dem oberen Bereich "Standard Feed-Links" (<a href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png" target="_blank" rel="noopener noreferrer">Screenshot</a>)

<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "Otto" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für Cyberport</h4>
Die Vorgehensweise ist identisch zu MediaMarkt, SATURN und Otto. Wir haben daher keine eigenen Screenshots angefertigt.
<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a href="https://partner.cyberport.de/" target="_blank" rel="noopener noreferrer">Backend</a> von Cyberport einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://partner.cyberport.de/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke anschließend auf "Kampagnen &gt; <a href="https://partner.cyberport.de/campaigns-productdata.do">Produktdaten</a>". Wähle auf der linken Seite den gewünschten Feed aus.

<strong>Schritt 3:</strong> Du kannst jetzt im unteren Bereich (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png">Screenshot</a>) den Feed noch weiter filtern, z.B. nach einem Keyword (z.B. Fernseher) oder nach einem Hersteller (z.B. Apple). Du kannst ein <strong>*</strong> (Sternchen) als Wildcard nutzen.

<strong>Schritt 4:</strong> Solltest du einen Filter gesetzt haben, kopiere bitte die CSV-Format URL aus dem unteren Textfeld unter dem Reiter "Gefilterte Feed-Links" (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-02.png">Screenshot</a>). Ansonsten kopiere bitte die CSV-Format URL aus dem oberen Bereich "Standard Feed-Links" (<a href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-mm-01.png" target="_blank" rel="noopener noreferrer">Screenshot</a>)

<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "Cyberport" an und nutze die kopierte Feed-URL.

<hr />

<h4>Anleitung für Connects</h4>
<strong>Schritt 1</strong>: Zunächst musst du dich mit deinem Partneraccount in das <a href="https://cct.connects.ch/" target="_blank" rel="noopener noreferrer">Backend</a> von Connects einloggen. Solltest du noch keinen Account haben, kannst du dich <a href="https://www.connects.ch/" target="_blank" rel="noopener noreferrer">hier</a> anmelden.

<strong>Schritt 2:</strong> Klicke anschließend auf "Programme &gt; <a href="https://cct.connects.ch/partner/programs/partnerships" target="_blank" rel="noopener noreferrer">Meine Partnerschaften</a>". Wähle auf der rechten Seite deinen gewünschtes Programm aus und klicke auf "Mehr Informationen".

<strong>Schritt 3:</strong> Sofern dieses Programm Produkt-Daten zur Verfügung stellt, kannst du auf der linken Seite auf Produktdaten klicken (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-11-18-webgains-02.png">Screenshot</a>).

<strong>Schritt 4:</strong> Ändere keine Spaltennamen, da sonst unser Script die Zuordnung zu den einzelnen Spalten verliert. Kopiere dir einfach die untenstehende CSV-URL und achte darauf das alle Haken gesetzt sind. (<a class="lightbox-text" href="/wp-content/uploads/affiliatetheme/2019/11/2019-12-02-connects-2.png">Screenshot</a>).

<strong>Schritt 5:</strong> Lege im Backend des CSV Importers einen neuen Feed mit dem Template "Connects" an und nutze die kopierte Feed-URL. <strong>Der Name des Feeds wird in diesem Fall auch als Shop-Name für alle Produkte verwendet.</strong> Achte daher hier auf eine sinnvolle Benennung.

<hr />

<h4>Weitere Shops?</h4>
Wir wissen, dass es viele weitere Shops gibt, die hier oben nicht erwähnt wurden. Gerne kannst du dir  weitere Shops in unserem Forum wünschen und wir bringen neue Import-Möglichkeiten in kommenden Updates. Da jeder Shop aber eine komplett unterschiedliche CSV hat, müssen wir das Ganze mit eigens gebauten Templates in ein Format migrieren, mit welchem unser Theme arbeiten kann.
<h3>ADCELL</h3>
Mit dieser Schnittstelle stehen Dir die CSV-Dateien von deinen Adcell Partnerprogrammen zur Verfügung.

Da Adcell keinen Webservice bietet, müssen wir in diesem Fall auf die CSV-Schnittstelle zurückgreifen. Sobald eine Suche ausgeführt wird, wird die neuste CSV-Datei heruntergeladen und aktualisiert. Daher ist es zwingend notwendig das du im Uploads-Verzeichnis Schreibrechte gesetzt hast.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen, um eine Verbindung zu Adcell herstellen zu können.
<h4>Benutzername</h4>
Der Benutzername ist zeitgleich auch dein Login bei Adcell. Meistens bestehend aus Zahlen, z.B: 18487928
<h4>Passwort</h4>
Das Passwort für die Schnittstelle (v2) findest du so:
<ol>
 	<li>Gehe zu <mark>Mein ADCELL</mark> &gt; <mark>Einstellungen</mark></li>
 	<li>Klicke auf <mark>API-Passwort</mark></li>
 	<li>Hier kannst du dein API-Passwort setzen, welches du dann in der Schnittstelle eintragen musst. <strong>Wichtiger Hinweis:</strong> Das Passwort darf keine Sonderzeichen enthalten!</li>
</ol>
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren um diese später noch zu bearbeiten bevor diese öffentlich sichtbar sind. Alternativ kannst du diese auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Um die Suche zu starten, ist es notwendig das du vorher ein Partnerprogramm auswählst. Warte einen kurzen Moment bis das Feld "CSV-Datei" gefüllt wurde und wähle eine passende Datei aus. Jetzt kannst du die Suche nach einem Keyword starten.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von belboon übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h3>affilinet</h3>
Mit dieser Schnittstelle stehen dir viele affilinet-Partnerprogramme zur Verfügung. Beachte bitte das nicht jedes Partnerprogramm bei affilinet auch für den Webservice freigegeben ist und entsprechend Daten liefert. Überprüfe einfach vorher ob das gewünschte Partnerprogramm auch die Daten liefert.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu affilinet herstellen zu können.
<h4>Benutzername &amp; Passwort</h4>
Du findest diese Daten <a href="https://www.affili.net/de/knowledge-zone/developer-portal" target="_blank" rel="noopener">hier</a> (Login › Produkte › Webservices › Zugangsdaten › Produkt Webservice-Passwort). Ohne die Eingabe dieser Daten kannst du keine Verbindung zu affilinet herstellen. Achte darauf, dass du die korrekten Daten hinterlegt hast und dein Zugang aktiviert ist. Sobald du die Änderungen speicherst, wird versucht eine Verbindung aufzubauen. Das Ergebnis wird dir sofort mitgeteilt.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren, um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.

[alert alert="warning"]Wichtiger Hinweis: Sobald du einen Shop wählst, wird die Liste der Kategorien aktualisiert, das kann ein paar Sekunden dauern.[/alert]
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von affilinet übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des Kaufen-Buttons für alle affilinet Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von affilinet gibt es hier aber eine Besonderheit: Da Produkte theoretisch aus verschiedenen Shops / Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>Amazon</h3>
Die größte und meistgenutzte Schnittstelle ist die Amazon API. Du hast in dieser Schnittstelle Zugriff auf die meisten Produkte, die Amazon bietet.

Sobald du die Schnittstelle installiert hast (siehe Erste Schritte), findest du die Amazon API unter <mark>Import</mark> › <mark>Amazon</mark>.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu Amazon herstellen zu können.
<h4>Access Key ID &amp; Secret Access Key</h4>
Du findest diese Daten <a href="https://partnernet.amazon.de/gp/advertising/api/detail/main.html" target="_blank" rel="noopener">hier</a>. Ohne die Eingabe dieser Daten kannst du keine Verbindung zu Amazon herstellen. Achte darauf, dass du die korrekten Daten hinterlegt hast. Sobald du die Änderungen speicherst, wird versucht eine Verbindung aufzubauen, das Ergebnis wird dir sofort mitgeteilt.

Unter Umständen kann der Verbindungstest einige Sekunden dauern.
<h4>Land</h4>
Amazon bietet die Möglichkeit, Produkte aus verschiedenen Ländern zu nutzen. Wenn du Produkte des deutschen Marktplatzes verwenden willst, musst du hier Deutschland wählen. Beachte bitte das auch die Währung pro Land angepasst wird!
<h4>Partner ID</h4>
Bitte gib hier deine Partner ID an, mit der die Produkte verknüpft werden sollen.
<h4>Benachrichtigung</h4>
Es kommt vor, dass ein Produkt bei Amazon zum aktuellen Zeitpunkt nicht verfügbar ist. Die Richtlinien von Amazon schreiben vor, dass solche Produkte gekennzeichnet werden müssen. Du hast die Möglichkeit, dich darüber informieren zu lassen, wenn ein Produkt nicht mehr verfügbar ist oder sogar einstellen, dass es automatisch auf “Entwurf” gestellt wird.

<span style="text-decoration: underline;"><strong>E-Mail Benachrichtigung</strong></span>
Du bekommst ein Mal täglich einen Report über alle nicht (mehr) verfügbaren Produkte. So hast du jederzeit einen Überblick über solche Produkte. Die E-Mail wird an die angegebene Admin E-Mail Adresse von WordPress (<mark>Einstellungen</mark> › <mark>Allgemein</mark> › <mark>E-Mail Adresse</mark>) gesendet. Bitte achte darauf, dass die Reports nicht in deinem Spamfilter landen, damit du reagieren kannst.

<span style="text-decoration: underline;"><strong>Produkt als Entwurf setzen</strong></span>
Das Produkt wird automatisch als Entwurf gesetzt und verschwindet somit von deiner Seite, ist aber nicht gelöscht. Sobald das Produkt wieder verfügbar ist, wird es automatisch wieder veröffentlicht.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Kundenrezensionen</h4>
Wenn du diese Checkbox aktivierst, wird auf allen Produktseiten ein Link zu den Kundenrezensionen (externer Link zu Amazon) in den Tabs eingefügt.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Du hast hierzu mehrere Möglichkeiten:
<ul>
 	<li>Suche nach Keyword in Kategorie (min. 3 Buchstaben!)</li>
 	<li>Suche nach ASINs</li>
</ul>
<h4>Keywordsuche</h4>
Die einfachste und meistgenutze Methode ist die Suche nach Keywords. Du kannst z.B. nach “Samsung Galaxy S6” suchen und erhältst hierzu das passende Suchergebnis.

Bei den Suchergebnissen gibt es einige Vorgaben seitens Amazon:
<ul>
 	<li>maximal 10 Produkte pro Seite</li>
 	<li>maximal ca. 35 Produkte pro Suchanfrage (also maximal 3-4 Seiten)</li>
 	<li>Produkte die nicht verfügbar sind, werden nicht angezeigt / gesucht</li>
</ul>
Daher empfehlen wir dir, deine Suchanfrage via Keywords so genau wie möglich zu machen.
<h4>Suche nach ASINs</h4>
Du kannst Produkte auch anhand einer Liste von ASINs suchen. Bitte verwende 1 ASIN pro Zeile, trenne diese NICHT mit einem Komma oder Semikolon! Alternativ kannst du den ASIN Grabber nutzen. Eine URL könnte z.B. die Seite einer Kategorie sein. Der ASIN Grabber filtert dann alle ASINs der Seite und befüllt das Feld für die Suche. Anschließend kannst du direkt nach diesen ASINs suchen.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von Amazon übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. Dadurch kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des “Kaufen-Buttons” für alle Amazon Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.
<h4>Weitere Features der API</h4>
Automatische Aktualisierung von Preisen (Pflicht bei Amazon, wenn man Preise angeben möchte!)
Bereits importierte Produkte werden in den Suchergebnissen grün hinterlegt und mit einem Button zum direkten Bearbeiten versehen.

Amazon hat seit geraumer Zeit ebenfalls <mark>externe Produkte</mark>. Statt diese über Amazon zu kaufen, wird man auf eine externe Seite geleitet. Für diese Produkte gibt es keine Vergütung. Damit du nicht so ein Produkt erwischt, gibt es hierfür einen Warnhinweis in der Übersicht Provisionen werden Anhand von Preis / Kategorie (wenn übergeben) bereits im Backend angezeigt. Wir pflegen die Liste der Provisionen stetig - diese ist noch nicht vollständig.
<h3>belboon</h3>
Mit dieser Schnittstelle stehen dir viele belboon-Partnerprogramme zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen, um eine Verbindung zu belboon herstellen zu können.
<h4>Benutzername &amp; Passwort</h4>
Du findest diese Daten <a href="http://www.belboon.com/de/" target="_blank" rel="noopener">hier</a> (Login › Tools &amp; Services › Webservices). Als Benutzernamen wählst du deinen allgemeinen belboon Benutzer. Ohne die Eingabe dieser Daten kannst du keine Verbindung zu belbnoon herstellen. Achte darauf, dass du die korrekten Daten hinterlegt hast. Sobald du die Änderungen speicherst, wird versucht eine Verbindung aufzubauen. Das Ergebnis wird dir sofort mitgeteilt.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren um diese später noch zu bearbeiten bevor diese öffentlich sichtbar sind. Alternativ kannst du diese auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von belboon übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des “Kaufen-Buttons” für alle belboon Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von belboon gibt es hier aber eine <strong>Besonderheit:</strong> Da Produkte theoretisch aus verschiedenen Shops/Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>CJ Affiliate</h3>
<div class="alert alert-danger">Wichtige Änderungen zur Authentifizierung mit dem Update 1.2!</div>
Mit dieser Schnittstelle stehen dir viele CJ Affiliate Partnerprogramme zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu CJ Affiliate herstellen zu können. Erstelle dir bitte einen Account auf <a href="http://www.cj.com/" target="_blank" rel="noopener">CJ Affiliate</a>.
<h4>Developer Key - neu mit 1.2</h4>
Melde dich für den Developer Key im <a href="https://api.cj.com/sign_up.cj" target="_blank" rel="noopener">API Dashboard</a> von CJ an. Nutze hierzu die gleichen wie im normalen CJ Dashboard. Klicke im Dashbaord bitte auf "Authentication" und danach auf "<a href="https://developers.cj.com/account/personal-access-tokens" target="_blank" rel="noopener">Personal Access Tokens</a>". Erstelle einen neuen Token und gib diesem einen Namen, z.B. ATIO. Trage den generierten Token dann bitte unter "<strong>Developer Key</strong>" in den Einstellungen ein.
<h4>Website ID</h4>
Wenn du im Dashboard eingeloggt bist, klicke auf "<strong>Accounts</strong>" &gt; "<strong>Websites</strong>" und füge dort eine neue Seite hinzu. Anschließend findest du neben dem Seitennamen eine ID, diese trägst du in das Feld "<strong>Website ID</strong>" ein.
<h4>Company ID - neu mit 1.2</h4>
Die Company ID ist seit dem Update 1.2 pflicht. Diese findest du eingeloggt in deinem CJ Affiliate Portal. Du findest diese oben rechts neben deinem Firmennamen in Klammern. Siehe Screenshot.

<a class="lightbox" href="/wp-content/uploads/affiliatetheme/2017/06/cj-affiliate-company-id.png"><img class="alignnone size-full wp-image-187303" src="/wp-content/uploads/affiliatetheme/2017/06/cj-affiliate-company-id.png" alt="" width="1470" height="316" /></a>
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren, um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von CJ Affiliate übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des Kaufen-Buttons für alle CJ Affiliate Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von CJ Affiliate gibt es hier aber eine Besonderheit: Da Produkte theoretisch aus verschiedenen Shops / Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>eBay</h3>
<div class="alert alert-info">
<h4>Wichtiger Hinweis</h4>
Mit dem Update 1.3 wurde die neue API von eBay verbaut. Einige alte Produkte sind mit der neuen Schnittstelle nicht mehr aktualisierbar, da sich die interne ID bei eBay geändert hat. Sollten also Produkte nicht aktualisiert werden (erkennbar an der alten URL *rover.ebay.com*) muss das Produkt neu importiert werden.

</div>
Mit dieser Schnittstelle stehen dir die meisten Produkte von eBay zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen, um eine Verbindung zu eBay herstellen zu können.
<h4>App, Cert und Dev ID (ab Version 1.3)</h4>
Um die notwendigen Ids zu erhalten musst du folgende Schritte abarbeiten:
<ol>
 	<li>Im <a href="https://developer.ebay.com/join/" target="_blank" rel="nofollow noopener noreferrer">Developer Center</a> registrieren</li>
 	<li>Einloggen und <a href="https://developer.ebay.com/DevZone/account/default.aspx" target="_blank" rel="nofollow noopener noreferrer">Dashboard</a> öffnen</li>
 	<li>Application Title ausfüllen (z.B. AffiliateTheme)</li>
 	<li>Production: <strong>Create a keyset</strong></li>
 	<li>IDs kopieren und in den Einstellungen einfügen</li>
</ol>
<h4>Kampagnen ID</h4>
Damit die Verkäufe deinem Account zugeordnet werden können, musst du die Kampagnen ID ausfüllen. Folge diesen Schritten:
<ol>
 	<li>Im <a href="https://partnernetwork.ebay.com/" target="_blank" rel="nofollow noopener noreferrer">eBay Partner Network</a> einloggen / registrieren</li>
 	<li><a href="https://partner.ebay.com/secure/mediapartner/home/pview.ihtml" target="_blank" rel="nofollow noopener noreferrer">Dashboard öffnen</a></li>
 	<li>Den Reiter <a href="https://partner.ebay.com/secure/mediapartner/ads/view-flexi-flow.ihtml?execution=e1s1" target="_blank" rel="nofollow noopener noreferrer">Kampagnen</a> öffnen</li>
 	<li>Vorhandene Kampagnen-ID, ggf. neue anlegen und in den Einstellungen hinterlegen</li>
</ol>
<h4>Custom Tracking ID</h4>
Kann genutzt werden um das Tracking besser auszuwerten. Es wäre denkbar für jede Installation eine eigene Tracking ID zu hinterlegen um zu sehen von welcher Seite der Traffic kommt.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren um diese später noch zu bearbeiten bevor diese öffentlich sichtbar sind. Alternativ kannst du diese auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von eBay übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Registrierung für Marketplace Account Deletion</h4>
Ab dem <strong>31. August 2021</strong> müsst Ihr euch für die Marketplace Account Deletion registrieren. Ab Version 1.4 ist das mit unserem Plugin möglich.

Loggt euch im Developer Center an und öffnet die <a href="https://developer.ebay.com/my/push?env=production&amp;index=0" target="_blank" rel="noopener">Alerts &amp; Notifications</a>. Dort müsst Ihr unter dem Punkt "Marketplace Account Deletion" folgende Daten ergänzen:
<ul>
 	<li>Marketplace account deletion notification endpoint</li>
 	<li>Verification token</li>
</ul>
Diese Daten findet Ihr in eurer Installation unter Import &gt; eBay.

Nach dem Ihr die Daten unter Alerts &amp; Notifications gespeichert habt, wird eine Validierung durchgeführt. Sofern diese erfolgreich war, ist alles erledigt.
<h3>Tradedoubler</h3>
Mit dieser Schnittstelle stehen dir viele Tradedoubler Partnerprogramme zur Verfügung.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen um eine Verbindung zu Tradedoubler herstellen zu können.
<h4>Tradedoubler Produkt API Token</h4>
Zunächst musst du dir einen <a href="https://login.tradedoubler.com/public/aLogin.action?language=de&amp;country=DE" target="_blank" rel="noopener">Tradedoubler</a> Account erstellen. Wenn du im Dashboard eingeloggt bist, klicke auf "<strong>Sites</strong>" &gt; "<strong>Website hinzufügen</strong>" und füge dort eine neue Seite hinzu. Verifiziere anschließend deine Webseite. Sobald deine Seite verifiziert ist, klicke auf "<strong>Konto</strong>" &gt; "<strong>Tokens verwalten</strong>" und suche dir den Token mit den folgenden Eigenschaften heraus:
<ul>
 	<li>System = PRODUCTS</li>
 	<li>Typ = SITE</li>
 	<li>Name = Deine Webseite</li>
</ul>
Kopiere dir den Token aus der Spalte "Token" und füge diesen in den Einstellungen der Tradedoubler Schnittstelle ein.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren, um diese später noch zu bearbeiten, bevor diese öffentlich sichtbar sind. Alternativ kannst du die Produkte auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von Tradedoubler übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des Kaufen-Buttons für alle Tradedoubler Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von Tradedoubler gibt es hier aber eine Besonderheit: Da Produkte theoretisch aus verschiedenen Shops / Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.
<h3>zanox</h3>
Mit dieser Schnittstelle stehen dir viele zanox-Partnerprogramme zur Verfügung. Beachte bitte, dass nicht jedes Partnerprogramm bei zanox auch für den Webservice freigegeben ist und entsprechend Daten liefert. Überprüfe einfach vorher ob das gewünschte Partnerprogramm auch die Daten liefert.
<h4>Einstellungen</h4>
Zunächst musst du einige Einstellungen vornehmen, um eine Verbindung zu zanox herstellen zu können.
<h4>Connect ID &amp; Secret Key</h4>
Du findest diese Daten <a href="http://www.zanox.com/de/publisher/" target="_blank" rel="noopener">hier</a>(Login › Links &amp; Tools › API). Ohne die Eingabe dieser Daten kannst du keine Verbindung zu zanox herstellen. Achte darauf, dass du die korrekten Daten hinterlegt hast. Sobald du die Änderungen speicherst, wird versucht eine Verbindung aufzubauen. Das Ergebnis wird dir sofort mitgeteilt.
<h4>Produktstatus</h4>
Mit dieser Option kannst du festlegen, mit welchem Status neu importierte Produkte definiert werden. Du kannst z.B. neue Produkte erst einmal als Entwurf importieren um diese später noch zu bearbeiten bevor diese öffentlich sichtbar sind. Alternativ kannst du diese auch sofort veröffentlichen.
<h4>Beschreibung</h4>
Du kannst global festlegen, ob die Produktbeschreibung ebenfalls importiert werden soll oder nicht. Während des Importvorgangs für ein einzelnes Produkt, kannst du später noch einmal entscheiden, ob du die Beschreibung letztlich importieren willst oder nicht. Dies ist nur der globale Wert.
<h4>Suche</h4>
In diesem Tab kannst du nach Produkten über die API suchen. Nutze für die Suche ein Keyword. Je genauer du es definierst desto besser wird das Suchergebnis. Du hast die Möglichkeit, in allen vorhandenen Partnerprogrammen (Shop) und Kategorien zu suchen oder die Suche genau nach diesen Kriterien zu filtern.

[alert style="warning"]Beachte bitte: Sobald du einen Shop wählst, wird die Liste der Kategorien aktualisiert, das kann ein paar Sekunden dauern.[/alert]
<h4>Importvorgang</h4>
Nachdem die Suche abgeschlossen ist, geht es ans Importieren. Du kannst entweder über den Single-Import-Button (kleines “Plus-Zeichen” auf der rechten Seite) oder über Massenimport gewünschten Produkte importieren. Der Massenimport funktioniert über das Anhaken der jeweiligen Produkte und den Button “Ausgewählte Produkte importieren”.

Zusätzlich gibt es noch den Quick-Import (kleiner Blitz-Button neben dem “Plus-Zeichen”), der die Produkte automatisch veröffentlicht und alle Daten unverändert von zanox übernimmt. Die Daten können danach selbstverständlich ebenfalls bearbeitet werden, so wie bei den anderen zwei Import-Varianten.
<h4>API Log</h4>
In der API Log werden alle Ereignisse (Import, Aktualisierung, etc.) festgehalten. So kannst du jederzeit gewisse Ereignisse nachvollziehen. Die Log zeigt nur die letzten 200 Einträge, wenn es dir zu unübersichtlich wird, kannst du die Log auch manuell löschen.
<h4>Buttons</h4>
Hier hast du die Möglichkeit, die Button-Texte des “Kaufen-Buttons” für alle zanox Produkte anzupassen. Wenn du diese Felder leer lässt, werden die allgemeinen Texte verwendet.

Für alle Produkte von zanox gibt es hier aber eine <strong>Besonderheit:</strong> Da Produkte theoretisch aus verschiedenen Shops/Partnerprogrammen stammen könnten, kannst du mit einem Platzhalter auch den Namen des Shops platzieren. Die Eingabe würde so aussehen:

Jetzt bei %s kaufen

Die Ausgabe würde z.B. so aussehen:

Jetzt bei <mark>OTTO</mark> kaufen

Als Titel wird der für den Shop hinterlegten Artikeltitel (Post-Title) verwendet. Dieser kann nach Belieben angepasst werden.

<hr>


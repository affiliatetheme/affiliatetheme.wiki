## Allgemein

Hier findest du Informationen zu den allgemeinen Einstellungen des Themes.

Unter dem Punkt <mark>Optionen › Allgemein</mark> findest du einige grundlegende Einstellungen des Themes.
<h3>Suche</h3>
Hier kannst du Einstellungen für die WordPress Suche treffen. Dies umfasst Darstellung &amp; Funktion.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein sollen. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Beitragstypen</h4>
Im Standard durchsucht die WordPress Suche nur Beiträge. Hier kannst du bestimmen welche Inhalte deine Suche durchsuchen soll. Du kannst z.B. Produkte mit einschließen oder nur Produkte durchsuchen lassen.
<h4>Standard Beitragsytyp</h4>
Wenn du mehrere Beitragstypen ausgewählt hast, kannst du hier bestimmen aus welchem Beitragstyp die Ergebnisse zuerst angezeigt werden soll.
<h4>Tab: Alle</h4>
Wenn du mehrere Beitragstypen ausgewählt hast, wird ein Tab eingefügt, welcher Ergebnisse aus allen Beitragstypen darstellt. Diesen Tab kannst du hier deaktivieren.
<h3>Anpassen</h3>
An dieser Stelle bieten wir euch die Möglichkeit CSS und JavaScript zum Theme hinzuzufügen.
<h4>CSS</h4>
Das hier eingefügte CSS wird direkt Inline im Header geladen. Bitte an dieser Stelle kein Javascript oder HTML verwenden.

Keine Ahnung von CSS? Kein Problem! In unserem Blog findet Ihr ein Einsteigertutorial zum Thema CSS oder auch unsere CSS Basics Artikelserie.

Ein Beispiel für den CSS Code wäre:
<pre><code class="language-css">body {
	background: #eee;
	color: #333;
}
#wrapper {
	margin-top: 30px; 
}</code></pre>
<h4>JavaScript (Header / Footer)</h4>
Anschließend bieten wir noch zwei weitere Textfelder um JavaScript im Theme zu nutzen. Einmal für den Header und einmal für den Footer. Je nach Zweck des Codes. Diesen Bereich könnt Ihr nutzen um beispielsweise den <strong>Google Analytics Tracking Code</strong> einzubinden. Bitte achten darauf das Ihr in jedem Fall die script-Container mit einbindet!

Ein Beispiel für den Analytics Code wäre:
<pre><code class="language-javascript">&lt;script&gt;
  (function(i,s,o,g,r,a,m){i[&#039;GoogleAnalyticsObject&#039;]=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,&#039;script&#039;,&#039;https://www.google-analytics.com/analytics.js&#039;,&#039;ga&#039;);

  ga(&#039;create&#039;, &#039;UA-XXXXXXX-X&#039;, &#039;auto&#039;);
  ga(&#039;send&#039;, &#039;pageview&#039;);
&lt;/script&gt;</code></pre>
<h3>Scripte</h3>
<h4>Font-Awesome</h4>
Font-Awesome ist eine Icon-Font (Schriftart) zum Darstellen von Icons, ohne diese als Bilddatei hinterlegen zu müssen. Diese Icon-Font nutzen wir für einige Icons im Theme, wie z.B. die Social Buttons. Daher empfehlen wir Font-Awesome nicht zu deaktvieren.
<ul>
 	<li>Hier findest du alle Icons: <a href="http://fortawesome.github.io/Font-Awesome/icons/" target="_blank" rel="noopener">http://fortawesome.github.io/Font-Awesome/icons/</a></li>
 	<li>und hier  das Cheatsheet: <a href="http://fortawesome.github.io/Font-Awesome/cheatsheet/" target="_blank" rel="noopener">http://fortawesome.github.io/Font-Awesome/cheatsheet/</a></li>
</ul>

<hr />

<h4>Bootstrap</h4>
Das Bootstrap JavaScript wird für einige Theme Funktionen wie z.B: <strong>Slider</strong>, <strong>Tabs</strong>, <strong>Accordion</strong>, uvm. verwendet. Sofern du diese Funktionen NICHT benötigst, könntest du Bootstrap auch deaktivieren um einen Request zu sparen. Solltest du es deaktivieren, achte bitte darauf das alle Funktionen im Frontend fehlerfrei laufen.

<hr />

<h4>Magnific Popup (Lightbox)</h4>
Solltest du eine Lightbox benötigen kannst du unsere Theme-interne Lightbox nutzen - hierfür brauchst du kein weiteres Plugin.

Solltest du die WordPress Galerie nutzen, wird hier die Lightbox automatisch aktiviert, sofern die Vorschaubilder auch auf das große Bild verlinken. Wenn du die Lightbox im Inhalt deiner Seite verwenden möchtest, musst du dem Link-Element die zusätzliche Klasse <mark>.lighbox</mark> geben. Das würde dann so aussehen:
<pre><code class="language-xml">&lt;a href=&quot;http://bild.url/img.jpg&quot; class=&quot;lightbox&quot;&gt; &lt;img src=&quot;http://bild.url/img-thumbnail.jpg&quot; /&gt; &lt;/a&gt;</code></pre>
<h3>Social Buttons</h3>
Von Haus aus liefert unser Theme eigene Social Media Buttons mit. Dadurch musst du für diesen Punkt <strong>kein überladenes Plugin</strong> verwenden und es gibt auch keine Probleme mit der Darstellung.

Ein weiterer Pluspunkt ist, dass unsere Buttons dem deutschen <strong>Datenschutz</strong> gerecht werden, da hier erst beim Klicken auf den Button die Verbindung zu Facebook und Co. hergestellt wird.

Als Netzwerke (Buttons) gibt es aktuell
<ul>
 	<li>Facebook (like/share)</li>
 	<li>Twitter</li>
 	<li>Google+</li>
 	<li>LinkedIn</li>
 	<li>Pinterest</li>
 	<li>Xing</li>
 	<li>WhatsApp (natürlich nur auf mobilen Endgeräten)</li>
 	<li>E-Mail</li>
</ul>
Unterhalb der Netzwerkauswahl findest du eine Reihe an weiteren Funktionen.

So kann zum Beispiel der <strong>Zähler für die Social Signals</strong> de-/aktiviert werden, der Text kann de-/aktiviert werden und die Größe der Buttons kann definiert werden.

Bei der mobilen Ansicht werden die Texte und der Counter automatisch ausgeblendet.

Des Weiteren kannst du für die verschiedenen Bereiche der Webseite (Blog, Seiten, Produkte) die <strong>Position der Buttons bestimmen</strong> oder die Buttons komplett ausblenden.

Zusätzlich gibt es den Shortcode <code>[ socialbuttons ]</code> den du innerhalb des Contents definieren kannst, wenn du die Social Buttons zum Beispiel für Seiten deaktiviert hast und die Buttonleiste dennoch auf einer Seite darstellen möchtest.
<h3>Platzhalter</h3>
Solltest du nicht in jedem Blogbeitrag oder Produkt ein Bild definiert haben, kannst du Platzhalter-Bilder aktivieren. Im Standard wird ein Platzhalter-Bild mit dem affiliatetheme.io Logo angezeigt.

Um eigene Platzhalter-Bilder zu laden, bieten wir dir die Möglichkeit für jede Ausgabe ein eigenes Platzhalter-Bild zu definieren. Diese unterscheiden sich hauptsächlich in der Größe.

Die folgenden Größen stellen wir zur Verfügung:
<table class="table">
<thead>
<tr>
<th>Verwendung</th>
<th>Größe</th>
</tr>
</thead>
<tbody>
<tr>
<td>Auswahl von Produkten (Widget)</td>
<td>50px x 50px</td>
</tr>
<tr>
<td>Tabelle (Produkte)</td>
<td>100px x 100px</td>
</tr>
<tr>
<td>Thumbnail (Blog)</td>
<td>150px x 150px</td>
</tr>
<tr>
<td>Liste (Produkt)</td>
<td>162px x 162px</td>
</tr>
<tr>
<td>Grid (Produkt)</td>
<td>262px x 262px</td>
</tr>
<tr>
<td>Artikelbild (Sidebar 9/3, Blog)</td>
<td>263px x 138px</td>
</tr>
<tr>
<td>Artikelbild (Sidebar 8/4, Blog)</td>
<td>360px x 189px</td>
</tr>
<tr>
<td>Galerie (Produkt)</td>
<td>360px x 360px</td>
</tr>
<tr>
<td>Artikelbild Fullwidth (Sidebar 9/3, Blog)</td>
<td>848px x 446px</td>
</tr>
<tr>
<td>Artikelbild Fullwidth (ohne Sidebar, Blog)</td>
<td>1140px x 600px</td>
</tr>
</tbody>
</table>
<h3>Kontaktdaten</h3>
Der letzte Tab <mark>Kontakt</mark> beinhaltet einige vordefiniert Felder für deine Kontaktdaten, die zum Beispiel im Datenschutz, Impressum oder der Kontaktseite dargestellt werden können. So kann man mit wenig Aufwand jegliche Adressdaten ändern, sollte sich einmal etwas ändern oder du die Seite verkaufen.

Die einzelnen Felder können über die Shortcodes unterhalb des Namens überall ausgegeben werden.

<hr>

## Design

Hier findest du Informationen zu den Design-Einstellungen des Themes.

Unter dem Punkt <mark>Optionen › Design</mark> lässt sich der grundlegende Aufbau der Seite, also das Fundament, definieren. Du kannst bei jedem Bereich zwischen den Layout Optionen <mark>Fullwidth</mark> (Volle Breite) oder <mark>Boxed</mark> (zentrierte Darstellung der Seite) wechseln oder bestimmte Bereiche komplett ausblenden.

&nbsp;


<h3>Slider / Teaser</h3>

Die Optionen für den Slider / Teaser sind sehr überschaubar. Unter dem Punkt Optionen kannst du lediglich den Layout-Stil festlegen und die Slider global deaktivieren, falls gewünscht.

Jede Seite, jeder Beitrag sowie der Pagebuilder beinhalten ein eigenes Feld für den Slider sowie einzelne Optionen, wodurch sich dieser jedes Mal individuell einstellen lässt.

Die Optionen sind dann folgende:
<ol>
 	<li>Die <strong>Indikatoren</strong> (kleinen Pünktchen) lassen sich de/aktivieren</li>
 	<li>Die <strong>Pfeile</strong> können ebenfalls de/aktiviert werden</li>
 	<li>Auch der <strong>Zeitintervall</strong>, in dem der Slider automatisch wechselt, kann definiert werden</li>
 	<li>Ebenfalls kann der Effekt beim Wechseln vom 1. auf das 2. Bild definiert werden. Standardgemäß ist es bei Bootstrap so, dass die Bilder einfach von rechts nach links geschoben werden. Als weitere Optionen haben wir noch einen <strong>Fadeeffekt</strong> eingebaut.</li>
</ol>
[alert style="warning"]<strong>Hinweis:</strong> Diese Optionen greifen natürlich nur dann, wenn unten beim Punkt "Bilder" mindestens zwei Bilder ausgewählt sind. Ist nur ein Bild ausgewählt, ist der Slider nur ein ganz normaler Banner.[/alert]

In dem eben angesprochenen Punkt <mark>Bilder</mark> lassen sich die einzelnen “Slides” definieren. Hier haben wir mit einem sogenannten Repeaterfeld gearbeitet, das dir erlaubt unendlich viele Slides anzulegen.

Jedes dieser Repeaterfelder hat drei Optionen: Hintergrundfarbe, Bild und Text

Die <strong>Hintergrundfarbe</strong> kann definiert werden, wenn das Bild zum Beispiel nur halb so breit wie die Seite ist und einen Farbverlauf nach außen hat. Dadurch wirkt der Slider, als würde er über die komplette Seite gehen.

Aber auch, wenn du kein Bild verwendest, sondern <strong>nur Text</strong> kann dieser Balken mit der Hintergrundfarbe eingefärbt werden.

Wie schon angesprochen, kann auch nur ein Bild verwendet werden. Dann wird aus dem Solider ein <strong>statischer Banner</strong>.


<h3>Breadcrumbs</h3>

Für die Verwendung der Breadcrumbs benötigst du das WordPress SEO Plugin von Yoast.

Ansonsten lässt sich auch hier wieder die Layout-Option wählen und du kannst entscheiden, ob die Breadcrumbs unter der Navigation oder über dem Footer dargestellt werden sollen.


<h3>Content</h3>

Für den Content-Bereich lässt sich lediglich die Layout-Option <mark>Fullwidth</mark> oder <mark>Boxed</mark> wählen.



<h3>Footer</h3>

Neben den bekannten Layout-Optionen lässt sich der Footer auf <mark>Sticky</mark> setzen. Das bedeutet, egal wie hoch deine Seite ist, der Footer sitzt immer am unterem Bildschirmrand.

[alert style="warning"]<strong>Hinweis:</strong> Diese Option geht jedoch nur, wenn die nächste Option "Widget" deaktiviert ist.[/alert]

Sobald diese Option jedoch aktiviert ist findest du unter <mark>Design › Widgets</mark> 4 weitere Widget-Bereiche, in denen du alle in WordPress vorhandenen Widgets definieren kannst um einen <em>"großen Footer"</em> zu erstellen.

Innerhalb des Footer (unterer / kleinerer Teil) kannst du, wie in der Topbar, einen Text (z.B. Copyright) sowie eine Navigation (z.B. für Datenschutz &amp; Impressum) definieren.

Außerdem hast du hier die Möglichkeit unsere Webseite in deinem Footer zu verlinken ("<strong>Zeige uns deine Liebe</strong>"). Der Link wird aber nur auf der Startseite im Footer platziert! Wir würden uns freuen! &lt;3


<h3>Allgemein</h3>

In diesem Tab wird das Grundlayout definiert. Zudem kannst du hier das <strong>Logo</strong> (ebenfalls für Retina Displays), sowie das <strong>Favicon</strong> und das <strong>Apple Touch Icon</strong> definieren.

[alert style="danger"]<strong>Wichtiger Hinweis:</strong> Wenn du das Layout hier auf "Boxed" stellst, kannst du die nachfolgenden Bereiche nicht mehr auf "Fullwidth" stellen. Sollen also bestimmte Bereiche, wie etwa der Header und die Navigation über die komplette Seite gehen, stell diese Option bitte auf "Fullwidth" und die nachfolgenden Elemente jeweils auf "Boxed".[/alert]


<h3>Topbar</h3>

Bei der Topbar sind die Einstellungen relativ überschaubar. Du kannst diese ein- und ausschalten, die Layoutbreite wählen und den Aufbau definieren. Gedacht ist es so, dass es zum einen eine Navigation und zum anderen ein Textfeld gibt. Diese können ebenfalls in der Position (links/rechts) getauscht werden.

[alert style="info"]<strong>Tipp:</strong> Um die Navigation für die Topbar zu definieren, gehe bitte unter "Design › Menü", lege dort eine neue Navigation an und wähle unten den Haken bei "Topbar".[/alert]


<h3>Header</h3>

In diesem Tab lässt sich der eigentliche Kopfbereich der Seite definieren. Neben der bereits bekannten Layout-Optionen gibt es hier den Punkt <mark>Aufbau</mark>.

Hier haben wir 3 Headervarianten vordefiniert:
<ol>
 	<li>Du kannst das <strong>Logo über der Navigation</strong> anzeigen lassen, in dem Fall kannst du auch den leeren Raum rechts neben dem Logo über das unten stehende “Textfeld” füllen, mit zum Beispiel USPs (unique selling propositions, z.dt. Alleinstellungsmerkmale) oder aber auch einen Werbebanner.</li>
 	<li>Als zweite Option kann das <strong>Logo links neben der Navigation</strong> stehen - in dem Moment fällt natürlich der Textbereich weg.</li>
 	<li>Und last but not least kann das <strong>Logo auch mittig</strong> definiert werden.</li>
</ol>
[alert style="info"]<strong>Tipp:</strong> Sollte die 3. Option verwendet werden, musst du unter "Design › Menü" eine zweite Navigation anlegen und diese dann als "Hauptnavigation (2)" definieren.[/alert]


<h3>Navigation</h3>

Die Navigation hat ebenfalls wieder ein paar nette Features, um die Seite etwas zu individualisieren.

Es lässt sich, wie immer das Layout definieren. Des Weiteren kannst du entscheiden, ob ein Dropdown Menü <strong>per Hover</strong> oder <strong>per Klick</strong> geöffnet werden soll.

Mit dem Häkchen bei <strong>Sticky Navigation</strong> dockt sich die Navigation beim Herunterscrollen auf der Seite am oberen Browser-Rand an.

Über die Punkte <strong>Desktop / Mobile Suche</strong> lässt sich ein Suchschlitz in die Navigation einbinden. Wenn mobile Suche aktiviert ist, wird beim Dropdown Menü auf dem Handy die Suche am unteren Ende angezeigt. Der Punkt Desktopsuche funktioniert hingegen nur, wenn der Header auf <mark>Logo oben, Navigation unten</mark> gesetzt ist. Dort wird dann in der Navigation ein Suchschlitz angezeigt.

<hr>

## Blog

Hier findest du Informationen zu den Blog-Einstellungen des Themes.

Als nächsten Hauptpunkt haben wir den <mark>Blog</mark>. Hier kann jedes einzelne Archiv (Kategorie-Übersicht, Datums-Archiv, Beiträge von Autoren, etc.) mit einigen Optionen angepasst werden.

&nbsp;

<h3>Single</h3>
An dieser Stelle findest du Einstellungen für die Beitragsseite.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Meta-Angaben</h4>
Mit dieser Einstellung kannst du "Meta-Angaben" für deinen Beitrag aktivieren. Dies umfasst folgende Informationen, welche du einzeln ausblenden kannst:
<ul>
 	<li>Veröffentlicht von</li>
 	<li>Datum</li>
 	<li>Kategorien</li>
 	<li>Schlagwörter</li>
 	<li>Kommentare</li>
</ul>
Zudem kannst du bestimmten auf welcher Position im Beitrag diese Informationen erscheinen sollen.
<h4>Authorenbox</h4>
Mit diesem Feature kannst du Informationen zum Author einblenden (Bild + Biografie).
<h4>Ähnliche Beiträge</h4>
Nun folgt ein etwas umfangreicherer Punkt, die <mark>ähnlichen Beiträge</mark>. Erst einmal lassen sich diese wie alles andere de-/aktivieren. Wenn du sie aktivierst, gibt es noch einige weitere Einstellungen.

Zum Beispiel, wie viele ähnliche Beiträge angezeigt werden sollen.

Dann das Layout. Hier können Beiträge als <mark>Raster (Grid)</mark> <small>(Beispiel)</small> dargestellt werden. Hierbei befinden sich 3 Beiträge mit Bild nebeneinander. Die zweite Option ist die <mark>Thumbnail (List)</mark>. Hier werden Bilder links dargestellt und der Text erscheint rechts, also - was den Aufbau angeht - ähnlich wie die Blog-Ansicht "Thumbnail". Alternativ können die Beiträge auch einfach nur als <mark>normale Liste</mark> angezeigt werden.

Anschließend kann du noch einen <mark>Filter</mark> einstellen. Entweder, wenn kein Filter gesetzt ist, werden einfach X zufällige Beiträge gezogen. Wenn du es etwas spezifischer brauchst, kannst du die Sortierung auch anhand der <mark>Kategorie</mark> oder den <mark>Schlagworten</mark> (oder beides) definieren. D.h. es werden nur Beiträge aus der gleichen Kategorie (und/oder mit den gleichen Schlagwörtern) angezeigt, die natürlich schon eher "ähnlich" sind. Abschließend kannst du noch die <mark>Sortierung</mark> festgelegen.
<h4>Artikel Navigation</h4>
Dieser Punkt betrifft die <mark>Artikel Navigation</mark>. Über diesen Punkt kannst du am Ende der Seite zum vorherigen oder nächsten Beitrag navigieren.
<h3>Allgemein</h3>
An dieser Stelle findest du allgemeine Einstellungen für den Blog.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Aufbau der Beiträge</h4>
Definiere hier in welchem Stil die Blogbeiträge auf der Blog-Seite dargestellt werden sollen.
<h4>Länge des Auszugs</h4>
Bestimme hier die länge des automatischen Auszugs eines Blogbeitrags. Dieser wird in allen Übersichten (Blog sowie alle Archive) genutzt.
<h3>Autoren Archiv</h3>
An dieser Stelle findest du Einstellungen für das Autoren Archiv.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Aufbau der Beiträge</h4>
Definiere hier in welchem Stil die Blogbeiträge auf der Blog-Seite dargestellt werden sollen.
<h3>Datums Archiv</h3>
An dieser Stelle findest du Einstellungen für das Datums Archiv.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Aufbau der Beiträge</h4>
Definiere hier in welchem Stil die Blogbeiträge auf der Blog-Seite dargestellt werden sollen.
<h3>Kategorie Archiv</h3>
An dieser Stelle findest du Einstellungen für die Kategorie-Archive.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Aufbau der Beiträge</h4>
Definiere hier in welchem Stil die Blogbeiträge auf der Blog-Seite dargestellt werden sollen.
<h3>Schlagwörter Archiv</h3>
An dieser Stelle findest du Einstellungen das Schlagwörter Archiv.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Aufbau der Beiträge</h4>
Definiere hier in welchem Stil die Blogbeiträge auf der Blog-Seite dargestellt werden sollen.

<hr>

## Produkte

Hier findest du Informationen zu den Produkt-Einstellungen des Themes.

[alert style="danger"]<strong>Wichtiger Hinweis:</strong> Nach Änderungen in dieser Sektion ist es oft notwendig die "Permalinks" deiner Installation neu zu speichern. Das verhindert in den meisten Fällen einen 404 Fehler in deinem Frontend. Öffne hierzu einfach den Punkt "Einstellungen › Permalinks". Das einfache Aufrufen speichert bereits die Permalinks bereits.[/alert]

<em>Wir haben kritische Stellen mit einem roten Ausrufezeichen <code>(!)</code> versehen - bei diesen Einstellungen solltest du unbedingt deine Permalinks speichern.</em>

&nbsp;
<h3>Taxonomien</h3>
Der Einsatz von Taxonomien ist sehr praktisch und wird empfohlen, wenn du viele Produkt besitzt und diese kategorisieren möchtest.

Grob gesagt sind Taxonomien das, was bei Beiträgen die Kategorien oder Schlagwörter sind. Wir bieten dir die Möglichkeit hiervon unendlich viele anzulegen. Um es aber für dich und den Besucher übersichtlich zu gestalten, ist es ratsam nur sinnvolle Kategorisierungen zu nutzen, als Beispiele:
<ul>
 	<li>Hersteller / Marke</li>
 	<li>Typ / Art</li>
</ul>
Sobald du eine Taxonomie angelegt hast, kannst du während der Produktbearbeitung das Produkt entsprechend zuordnen, die Felder hierfür findest du in der rechten Spalte unterhalb des Veröffentlichen-Buttons und des Beitragsbildes.
<h4>Taxonomie anlegen</h4>
Wenn du eine Taxonomie anlegst, gilt es folgende Felder auszufüllen:
<table class="table table-bordered table-striped js-options-table">
<thead>
<tr>
<th>Name</th>
<th>Beschreibung</th>
</tr>
</thead>
<tbody>
<tr>
<td>Name</td>
<td>Wird u.A. im Backend und Frontend als Bezeichnung ausgegeben</td>
</tr>
<tr>
<td>Datenbank-Name</td>
<td>Dieser Wert wird für die Speicherung in der Datenbank genutzt sowie für den Slug in der URL. Achte darauf das du in diesem Feld keine Leerzeichen, Sonderzeichen und Großbuchstaben verwendest.</td>
</tr>
<tr>
<td>Abweichender Permalink</td>
<td>Wenn der Permalink (Slug) vom Datenbank-Namen abweichen soll, kannst du dies hier definieren.</td>
</tr>
<tr>
<td>Hierarchie</td>
<td>WordPress bietet 2 Typen von Taxonomien, eine mit Hierarchie und eine ohne Hierarchie. Am besten vergleicht man das mit den beiden Taxonomien aus dem Bereich Beiträge:
<ul>
 	<li><strong>Kategorien:</strong> mit Hierarchie (du kannst mehrere Ebenen definieren)</li>
 	<li><strong>Schlagwörter:</strong> ohne Hierarchie (du kannst KEINE Unter-Ebenen definieren)</li>
</ul>
</td>
</tr>
<tr>
<td>Frontend</td>
<td>Du hast die Möglichkeit die Taxonomie im Frontend direkt anzeigen zu lassen, diese wird dann auf der Detailseite oder in der Grid-/Listenansicht oberhalb der Eigenschaften ausgegeben. Wenn du diesen Haken nicht setzt, kannst du die Taxonomie aber trotzdem für den Filter nutzen oder in der Navigation einsetzen.</td>
</tr>
<tr>
<td>Darstellung</td>
<td>Unter diesem Punkt bestimmst du die Produktdarstellung auf der automatischen Archiv-Seite deiner Taxonomie.</td>
</tr>
<tr>
<td>Sidebar</td>
<td>Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.</td>
</tr>
<tr>
<td>Verhältnis (Inhalt / Sidebar)</td>
<td>Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.</td>
</tr>
<tr>
<td>Sortierung</td>
<td>Bestimme die Sortierung der Produkte auf der Archiv-Seite.</td>
</tr>
<tr>
<td>Reihenfolge</td>
<td>Bestimme die Reihenfolge der Produkte auf der Archiv-Seite.</td>
</tr>
<tr>
<td>Produkte pro Seite</td>
<td>Bestimme wieviele Produkte pro Seite angezeigt werden sollen. Achtung: WordPress hat Probleme mit dieser Einstellung - nutze den gleichen Wert wie unter <mark>Einstellungen</mark> &gt; <mark>Lesen</mark> definiert.</td>
</tr>
<tr>
<td>Benutzer-Filter</td>
<td>Soll der User einen Filter angezeigt bekommen in dem er die Darstellung sowie die Sortierung der Produkte manuell anpassen kann?</td>
</tr>
<tr>
<td>Beschreibung für den Filter</td>
<td>Dieser Hinweis wird im Filter (Page Builder / Sidebar) unterhalb der Auswahl angezeigt.</td>
</tr>
</tbody>
</table>
[alert style="warning"]<strong>Wichtiger Hinweis:</strong> Der Permalink muss einmalig sein und darf kein zweites Mal in der Installation vorkommen, zudem ist es von WordPress bereits reservierte Slugs, die nicht verwendet werden dürfen, die Liste findest du hier (<a href="https://codex.wordpress.org/Function_Reference/register_taxonomy#Reserved_Terms" target="_blank" rel="noopener">https://codex.wordpress.org/Function_Reference/register_taxonomy#Reserved_Terms</a>).[/alert]

Sobald du eine Taxonomie angelegt hast, solltest du die <strong>Permalinks neu speichern</strong> um einen 404-Fehler zu vermeiden.
<h3>Preisvergleich</h3>
An dieser Stelle findest du die Einstellungen für den <strong>Preisvergleich</strong>. Neben einer kleinen Erklärung, wie du den Preisvergleich via Shortcode ausgibst, kannst du folgende Einstellungen vornehmen:

Preisvergleich ausgeben

Du kannst den Preisvergleich global aktivieren. Sobald ein Produkt mehr als einen Preis hat, wird der Preisvergleich auf der Produktseite dargestellt. Alternativ kannst du auch den Preisvergleich nur für einzelne Produkte aktivieren, öffne dazu die Produktseite.

<hr />

Preisvergleich deaktivieren

Wenn du den Preisvergleich für einzelne Produkte aktiviert hast, kannst du diese mit dieser Option global deaktivieren. Das erspart dir die Arbeit jedes Produkt zu bearbeiten
<h3>Archiv</h3>
Diese Optionen beziehen sich auf das Archiv der Produkte. Sofern du dieses nicht unter <mark>Allgemein</mark> deaktiviert hast, kannst du hier einige Einstellungen bezüglich des Layouts und der Darstellung der Produkte vornehmen.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein sollen. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Layout</h4>
Bestimme die Darstellung der Produkte (Liste, Grid).
<h4>Produkte pro Seite</h4>
Lege die Anzahl der Produkte pro Seite fest. Der Wert <b>-1</b> steht für alle, es wird keine Pagination ausgegeben.
<h4>Darstellung</h4>
Unter diesem Punkt bestimmst du die Produktdarstellung auf der automatischen Archiv-Seite deiner Taxonomie.
<h4>Benutzer-Filter</h4>
Mit dieser Option bietest du deinen Besuchern die Möglichkeit die Sortierung sowie die Darstellung der Produkte manuell zu steuern. Hierfür wird oberhalb der Auslistung eine neue Leiste hinzugefügt.
<h3>Filter</h3>
Sofern du einen Filter nutzen willst, kannst du hier alle Einstellungen für die Filter-Seite festlegen.
<table class="table table-bordered table-striped js-options-table">
<thead>
<tr>
<th>von</th>
<th>bis</th>
<th>Stepvalue</th>
<th>Steps bei max.</th>
</tr>
</thead>
<tbody>
<tr>
<td>&lt;= 1
&gt;= 1
&gt;5
&gt;25
&gt;50
&gt; 200</td>
<td>&lt;= 5
&lt;= 25
&lt;= 50
&lt;= 200</td>
<td>0,01
0,1
0,5
1
5
10</td>
<td>(100 Steps)
(50 Steps)
(50 Steps)
(50 Steps)
(40 Steps)
(10 Steps)</td>
</tr>
</tbody>
</table>
<strong>Grundlagen des Filters:</strong> Um den Filter zu nutzen, musst du zunächst eine Seite anlegen, welche einen beliebigen Namen trägt, z.B. Filter oder Produktauswahl. Dieser Seite musst du anschließend das Template Filter zuweisen.

Die Grundlagen für den Filter sind gelegt. Jetzt kannst du einen oder mehrere Filter auf deiner Seite platzieren. Dazu hast du 2 verschiedene Methoden zur Verfügung:

<strong>Der horizontale Filter im Page Builder:</strong> Im Page Builder hast du die Möglichkeit einen horizontalen Filter einzusetzen. Füge einfach das Element “Filter” an der gewünschten Stelle hinzu und wähle aus, welche Elemente dem Nutzer zur Verfügung stehen sollen. Du hast die Auswahl zwischen folgenden Elementen:
<ul>
 	<li>Preis</li>
 	<li>Bewertung</li>
 	<li>Taxonomien</li>
 	<li>Eigene Felder</li>
</ul>
Die “Eigenen Felder” haben eine Besonderheit: Es werden nur Felder des Typs <mark>Nummer</mark>, <mark>Ja/Nein</mark> und <mark>Auswahlfeld</mark> angezeigt. Alle weiteren Feldtypen sind nicht filterbar.

Felder des Typs <mark>Nummer</mark> werden automatisch als Slider dargestellt. Hier ein Beispiel:

<strong>Das Filter-Widget <small>(Beispiel)</small>:</strong> Du kannst das Filter-Widget in jede vorhandene Sidebar einbinden. Du findest das Widget unter <mark>Design › Widgets</mark> unter dem Namen <mark>affiliatetheme.io › Filter</mark>. Nachdem du es eingesetzt hast, hast du die gleichen Optionen wie im horizontalen Filter im Page Builder, du kannst wählen zwischen:
<ul>
 	<li>Preis</li>
 	<li>Bewertung</li>
 	<li>Taxonomien</li>
 	<li>Eigene Felder</li>
</ul>
Nach dem Speichern erscheint in der Sidebar an der gewünschten Position der Filter. In dem Widget hat der User jederzeit die Möglichkeit, die bereits eingestellten Parameter zurückzusetzen, dazu dient der Link “Filter zurücksetzen”.

In den <mark>Optionen</mark> › <mark>Produkte</mark> › <mark>Filter</mark> kannst du zusätzlich noch die Ausgabe der Produkte auf der Filter-Seite bestimmen. Du hast folgende Möglichkeiten:
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Filter-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Layout</h4>
Bestimme die Darstellung der Produkte (Liste, Grid).
<h4>Produkte pro Seite</h4>
Lege die Anzahl der Produkte pro Seite fest. Der Wert <b>-1</b> steht für alle, es wird keine Pagination ausgegeben.
<h4>Benutzer-Filter</h4>
Mit dieser Option bietest du deinen Besuchern die Möglichkeit die Sortierung sowie die Darstellung der Produkte manuell zu steuern. Hierfür wird oberhalb der Auslistung eine neue Leiste hinzugefügt.
<h3>Preise</h3>
Hier findest du einige Einstellungen zu den Preisen deiner Produkte.
<h4>Preise global deaktivieren</h4>
Mit dieser Option kannst du die Preise auf deiner ganzen Seite deaktivieren.
<h4>Alter Preis</h4>
Dieses Feature ist sehr interessant. Wenn du diese Option aktivierst, wird der angegebene alte Preis (z.B. OVP) durchgestrichen neben dem aktuellen Preis angezeigt.

Wenn du z.B. ein Amazon, affilinet oder zanox Produkt über die API nutzt und bei der Preisaktualisierung festgestellt wird, dass ein billigerer Preis vorhanden ist, wird automatisch der alte teurere Preis in das Feld für den alten Preis eingetragen.
<h4>Preisformat</h4>
Hier kannst du das Format deiner Preisangaben festlegen.
<h4>Standardwährung</h4>
Bestimme hier die Standardwährung deiner Produkte. <strong>Achtung:</strong> Dies gilt nur für neue Produkte - nicht für bestehende!
<h4>Position der Währung</h4>
Hier kannst du wählen wie die Währung angezeigt werden soll.
<h4>Allgemeiner Hinweis (z.B. für Mehrwertsteuer)</h4>
Wird u.A. unterhalb des Preises angezeigt. Dieser Hinweis kann für jedes einzelne Produkt überschrieben werden. Das Feld findet man neben der Währung. Im Standard ist hier die Angabe "inkl. 19% gesetzlicher MwSt." vermerkt.
<h4>Preisaktualisierung</h4>
Bestimmte hier das Ausgabeformat für die Preisaktualisierung. Die Preisaktualiserung ist ein wichtiger Bestandteil, wenn du z.B. Produkte von Amazon bewirbst.
<h4>Hinweis zur Preisaktualisierung anzeigen auf</h4>
Hier kannst du bestimmen wo der Preishinweis angezeigt werden soll.
<h4>Automatische Sortierung nach Preis deaktivieren</h4>
Im Standard werden Preise in deinem Produkt nach speichern nach dem Preis sortiert, damit der günstigste Preis immer oben steht. Wenn du dies nicht möchtest und lieber eine eigene Reihenfolge festlegen möchtest, dann deaktiviere die Sortierung der Preise hier.
<h3>Single</h3>
An dieser Stelle hast du einige Eigenschaften um die Produktdetail-Seite anzupassen.
<h4>Sidebar</h4>
Bestimme die Position deiner Sidebar auf der Filter-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar)</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Preisverlauf</h4>
Mit dieser Einstellung kannst du den Preisverlauf aktivieren. Nach dem dieser aktiviert wurde, erscheint auf der Detailseite ein Preisverlauf. Es kann aber durchaus ein paar Tage dauern bis für die Chart genügend Daten (Preisänderungen) gesammelt wurden. Ein Beispiel für den Preisverlauf findest du <a href="http://demo01.affiliatetheme.io/produkt/irobot-roomba-650/" target="_blank" rel="noopener">hie</a>r.
<h4>Bewertungen durch Benutzer</h4>
Mit diesem Feature ermöglichst du Besuchern deiner Seite Produkte direkt in den Kommentaren zu bewerten. Dies beeinflusst die Sternebewertungen. <strong>Achtung</strong>: Du musst hierfür die Kommentare (Erfahrungsberichte) aktiviert haben!
<h4>Ähnliche Produkte</h4>
Dieser Punkt ist etwas komplexer. Du hast die Möglichkeit, zu jedem Produkt auch "ähnliche Produkte" darzustellen, das hilft dem Besucher ggf. passende Produkte zu finden und steigert somit auch die Interaktion und Verweildauer des Besuchers. Die ähnlichen Produkte erscheinen (sofern aktiviert) in einem Tab unterhalb der Produktdetails. Du hast einige Möglichkeiten, um die ähnlichen Produkte bestmöglich zu filtern:

<span style="text-decoration: underline;"><strong>Auswahl einschränken: </strong></span>Nach welchem Kriterium sollen die Produkte in der Datenbank gefiltert werden? Du hast die Möglichkeit, die Produkte nach vorhandenen Taxonomien zu filtern. Wenn du also ein Produkt mit der Taxonomie Hersteller und dem Wert “Siemens” markiert hast, werden weitere Produkte des selben Herstellers gesucht.

<span style="text-decoration: underline;"><strong>Anzahl der Produkte:</strong></span> Hier kannst du die Anzahl der Produkte festlegen, die maximal angezeigt werden soll. Bedenke bitte: Es gibt vermutlich nicht zu jedem Produkt x Produkte die diesem ähneln – also wirst du ggf. auch weniger Produkte angezeigt bekommen.

<span style="text-decoration: underline;"><strong>Layout:</strong></span> Bestimme die Darstellung der Produkte (Liste, Grid).

<span style="text-decoration: underline;"><strong>Sortierung:</strong></span> Bestimme die Sortierung der Produkte.

<span style="text-decoration: underline;"><strong>Reihenfolge:</strong></span> Bestimme die Reihenfolge der Produkte.
<h4>Zubehör</h4>
Du hast die Möglichkeit, zu einem gewissen Produkt auch das direkt das passende Zubehör zu verlinken. Wenn du beispielsweise Skateboards anbietest, kannst du direkt einen Helm oder andere Schutzkleidung verlinken. Das Zubehör erscheint, wie auch die ähnlichen Produkte, in einem Tab unterhalb der Produktdetails.

<span style="text-decoration: underline;"><strong>Layout: </strong></span>Bestimme die Darstellung der Produkte (Liste, Grid).
<h4>Produktdaten</h4>
Wenn du sehr viele Eigenschaften für deine Produkte verwendest, kannst du diese auch einem extra Bereich (z.B. Tab) auf deiner Produktseite anzeigen lassen, dieses Feature nennen wir : Produktdaten. Wenn du die Produktdaten aktivierst, kannst du eine Feld-Gruppe mit der Regel <mark>Ansicht</mark> = <mark>Produktdaten</mark> auf diese Position legen. Den umgang mit Feld-Gruppen &amp; Regeln beschrieben wir sehr ausführlich in diesem Blogbeitrag.
<h4>Tabs</h4>
Standardmäßig werden Informationen wie Beschreibung, Erfahrungsberichte, ähnliche Produkte oder Zubehör in Tabs angezeigt. Wenn du eine Darstellung ohne Tabs möchtest, musst du diese Einstellung aktivieren.
<h3>Sonstiges</h3>
In diesem Tab befinden sich einige Informationen, die wir so direkt nicht zuordnen konnten aber dennoch sehr wichtig sind. Du hast folgende Einstellungen:
<h4>Produktbilder direkt verlinken</h4>
Mit dieser Option werden die Produktbilder direkt auf die Ziel-URL verlinkt.
<h4>Linkziel für externe Produkte</h4>
Hier kannst du das Linkziel für ausgehende Links (z.B. Produktlink) bestimmen.
<h4>Sterne-Bewertungen deaktivieren</h4>
Mit dieser Einstellung kannst du die Sterne-Bewertungen global deaktivieren.
<h4>Eigene Bewertungen (Reviews) deaktivieren</h4>
Mit dieser Einstellung kannst du die Eigenen Bewertungen (Reviews) global deaktivieren.

Fallback für Ja/Nein Feld

Wenn du ein Ja/Nein-Feld für Produkteigenschaft nutzt, kannst du hier festlegen, was angezeigt werden soll, wenn das Feld gechecked wurde oder nicht. Standardmäßig ist für "Ja" ein Häkchen und für "Nein" ein Kreuz.

Du kannst in diesem Feld HTML Code verwenden, z.B. für ein Font-Awesome Icon. Eine Liste von passenden Icons findest du hier oder hier.

Du hättest z.B. auch die Möglichkeit, ein einfaches Bild zu nutzen. Hierzu müsstest du das img-Tag (http://wiki.selfhtml.org/wiki/HTML/Multimedia_und_Grafiken/Grafiken) nutzen.
<h4>Fallback für leere Felder in der Vergleichstabelle</h4>
Wenn in der Vergleichstabelle bei einem Produkt ein Feld nicht ausgefüllt ist, erscheint ein Fallback, dieser kann hier definiert werden.
<h4>Taxonomie im Grid-Layout</h4>
Mit dieser Option hast du die Möglichkeit in der Grid-Ansicht eine Taxonomie auszugeben. Das ist besonders dann sinnvoll, wenn du z.B. den Hersteller oder die Marke angeben willst. Die Ausgabe erfolgt oberhalb des Produkttitels. Wenn du diesen Punkt aktivierst, kannst du nebenstehend die Taxonomie auswählen, die hierfür genutzt werden soll.
<h4>Buttons außerhalb vom Overlay verstecken</h4>
Mit dieser Einstellung kannst du die Buttons außerhalb vom Overlay verstecken (Grid-Hover).
<h4>Buttons im Overlay verstecken</h4>
Mit dieser Einstellung kannst du die Buttons im Overlay verstecken (Grid-Hover).
<h4>Bilder im Overlay verstecken</h4>
Mit dieser Einstellung kannst du die Bilder im Overlay verstecken (Grid-Hover).
<h4>Text im Overlay verstecken</h4>
Mit dieser Einstellung kannst du den Text im Overlay verstecken (Grid-Hover).
<h3>Allgemein</h3>
<h4>Fakeshop <code>(!)</code></h4>
Sobald du den Fakeshop aktivierst, besitzt dein Shop keine Produktdetail-Seiten mehr und verlinkt sofort auf die Ziel URL, welche du im Produkt hinterlegst. Solltest du mehrere Preise pro Produkt definiert haben, wird immer der oberste Preis genommen. Für Fakeshops ist es generell nicht ratsam mehrere Preise pro Produkt zu pflegen.
<h4>Permalink <code>(!)</code></h4>
Mit dieser Option kannst du die URL Struktur der Produkte anpassen. Im Standard sind deine Produkte mit folgender URL aufrufbar:
<pre>http://deineurl.de/<mark>product</mark>/produkt-name/</pre>
Du kannst den Wert <mark>product</mark> nach Belieben anpassen oder komplett entfernen. Achte aber bitte darauf, dass das Entfernen des Slugs bei einigen Installationen zu 404-Fehlern führen kann. Prüfe danach deine Webseite unbedingt auf Fehler.
<h4>Archive Permalink <code>(!)</code></h4>
WordPress erstellt für jeden Beitrags-Typ automatisch ein Archiv, so auch für Produkte. Mit dieser Option kannst du die URL des Archives anpassen oder das Archiv komplett deaktivieren. Im Standard ist die Archive URL wie folgt:
<pre>http://deineurl.de/<code>product/</code></pre>
Solltest du das Archiv deaktivieren, musst du ggf. eine Weiterleitung für diese URL einrichten, da die Besucher andernfalls auf einer Fehlerseite landen könnten.
<h4>Cloaker <code>(!)</code></h4>
Mit dem Cloaker kannst du die Produkt Ziel-URLs verschleiern, so ist für den Besucher nicht sofort ersichtlich, auf welcher Seite er landen wird und die URLs sind zudem wesentlich kürzer. Darüber hinaus kannst du dadurch die ausgehenden Klicks einfacher tracken. Der Aufbau einer URL ist standardmäßig wie folgt:
<pre>http://deineurl.de/<code>out</code>/%product_id%/%price_id%/</pre>
Wenn du den Cloaker aktivierst, hast du zusätzlich die Möglichkeit die URL anzupassen. So kannst du den Part <code>/out/</code> verändern.

[alert style="danger"]<strong>Wichtiger Hinweis:</strong> Amazon.de verbietet theoretisch das Cloaken von URLs, da sie dadurch nicht wissen von welcher Unterseite der Besucher kam. Daher der Hinweis, dass du diese Funktion auf eigenes Risiko benutzt![/alert]
<h3>Buttons</h3>
An dieser Stelle kannst du die Ausgabe der Produktbuttons steuern. Das Theme hat generell zwei Arten von Buttons:
<ul>
 	<li>Details-Button</li>
 	<li>Kaufen-Button</li>
</ul>
<h4>Deaktivieren</h4>
Die Option "Deaktivieren" deaktiviert den jeweiligen Button global, so wird dieser an jeder Stelle im Theme ausgeblendet.

Buttons werden an verschiedenen Stellen angezeigt. An manchen Stellen ist mehr, an manchen Stellen weniger Platz. Daher haben wir uns dazu entschieden, zwei Varianten der Button-Texte anzubieten um ein optimales Ergebnis zu erzielen.
<h4>Beschriftung (lang)</h4>
Wird u.A. auf der Produktdetail-Seite verwendet, hier hast du ausreichend Platz.
<h4>Beschriftung (kurz)</h4>
Wird u.A. in der Grid-, List-, Tabellen- oder Widget-Darstellung verwendet. Bitte wähle eine kurze Beschriftung - der Platz ist knapp.
<h4>Buttons untereinander anzeigen</h4>
Diese Option bietet dir die Möglichkeit, in der Grid-Ansicht die Buttons auch untereinander anzeigen zu lassen. So gewinnst du u.A. mehr Platz.
<h4>Besonderheit: Shop-spezifische Texte</h4>
Sofern du eine Schnittstelle (Amazon, affilinet, zanox, ...) verwendest, hast du die Möglichkeit die Buttontexte, speziell für Produkte diesen Anbieters, anzupassen. Öffne hierzu die Einstellungen der Schnittstelle und klicke auf den Tab <mark>Buttons</mark>. Weitere Informationen hierzu findest du in den Beschreibungen der Schnittstellen.

<hr>

## Shops

Hier findest du Informationen zu den Shop-Einstellungen des Themes.

<h3>Allgemein</h3>

[alert style="danger"]<strong>Wichtiger Hinweis:</strong> Nach Änderungen in dieser Sektion ist es oft notwendig, die Permalinks deiner Installation neu zu speichern. Das verhindert in den meisten Fällen einen 404-Fehler im Frontend. Öffne hierzu einfach den Punkt <mark>Einstellungen &gt; Permalinks</mark>. Das einfache Aufrufen speichert die Permalinks bereits.[/alert]

Wir haben kritische Stellen mit einem roten Ausrufezeichen versehen - bei diesen Einstellungen solltest du unbedingt deine Permalinks speichern.
<h4>Permalink <code>(!)</code></h4>
Mit dieser Option kannst du die URL Struktur der Shops anpassen. Im Standard sind deine Shops mit folgender URL aufrufbar:
<pre>http://deineurl.de/shop/shop-name</pre>
Du kannst den Wert “shop” nach Belieben anpassen oder komplett entfernen. Achte aber bitte darauf, dass das Entfernen des Slugs bei einigen Installationen für 404-Fehlern führen kann. Prüfe danach genau deine Webseite auf Fehler.
<h4>Archiv Permalink <code>(!)</code></h4>
WordPress erstellt für jeden Beitragstyp automatisch ein Archiv, so auch für Shops. Mit dieser Option kannst du die URL des Archivs anpassen oder das Archive komplett deaktivieren.

Im Standard ist die Archive URL wie folgt:
<pre>http://deineurl.de/shop/</pre>
Solltest du das Archiv deaktivieren, solltest du ggf. eine Weiterleitung für diese URL einrichten, da die Besucher andernfalls auf einer Fehlerseite landen könnten.

<h3>Archiv</h3>

Hier kannst du Einstellungen für die Archiv-Seite vornehmen.
<h4>Sidebar:</h4>
Bestimme die Position deiner Sidebar auf der Archiv-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar):</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Shops pro Seite:</h4>
Definiere wieviele Shops du pro Seite angezeigt haben willst. Wenn du als -1 wählst, werden alle Shops OHNE Pagination angezeigt.
<h3>Single</h3>

Hier kannst du Einstellungen für die Single-Seite vornehmen.
<h4>Sidebar:</h4>
Bestimme die Position deiner Sidebar auf der Archive-Seite oder deaktiviere diese komplett.
<h4>Verhältnis (Inhalt / Sidebar):</h4>
Sofern du die Sidebar aktiviert hast, kannst du hier bestimmen, wie das Verhältnis von Inhalt und Sidebar sein soll. Du kannst also zwischen einer schmalen und breiteren Sidebar umschalten. Schaue einfach wie deine Widgets am besten wirken.
<h4>Shops pro Seite:</h4>
Definiere wieviele Shops du pro Seite angezeigt haben willst. Wenn du als -1 wählst, werden alle Shops OHNE Pagination angezeigt.
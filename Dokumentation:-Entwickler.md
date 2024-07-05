## Einleitung

Du bist Entwickler und willst unser Theme updatesicher anpassen?

Du bist Entwickler und willst unser Theme Updatesicher anpassen? Kein Problem! Wir verbauen in unserem Theme einige <mark>filter</mark> und <mark>actions</mark>, welche du mit eigenen Plugins oder einem Child-Theme direkt anpsprechen kannst.

Hier erklären wir Dir 2 Möglichkeiten, wie du unsere Actions und Filter nutzen kannst.

<h3>Child Theme</h3>

Wenn du ein Child-Theme nutzt kannst du die unten aufgeführten Funktionen einfach in die <mark>functions.php</mark>einfügen.

Öffne hierzu mit einem FTP-Programm deine Installation und gehe in den Ordner: <mark>/wp-content/themes/affiliatetheme-child/</mark>. Dort findest du die <mark>functions.php</mark> welche du mit einem beliebigen Editor bearbeiten kannst. Füge die neue Funktion immer an das Ende der Datei ein!

<h3>MU Plugins</h3>

Eine weitere Möglichkeit Funktionen einzubinden wäre ein <mark>mu-plugins</mark>. Im Endeffekt ist das ein „mini“-Plugin welches nicht im WordPress Backend angezeigt wird. Es wird also immer geladen und kann nur deaktiviert werden, in dem man die Datei aus dem Ordner wieder entfernt.

Öffne hierzu mit einem FTP-Programm deine Installation und gehe in den Ordner: <mark>/wp-content/mu-plugins/</mark>. Falls dieser Ordner nicht existiert, lege Ihn bitte an.

In diesem Ordner legst du eine neue Datei an, wie diese heißt ist egal. Es muss aber eine <mark>.php</mark>-Datei sein und sollte so benannt werden das du später weißt was dort enthalten ist.

In die erste Zeile der Datei fügst du ein <mark>&lt; ?php</mark> ein. Bitte ohne das Leerzeichen vor dem Fragezeichen ein. Danach kannst du direkt die gewünschte Funktion einfügen.

<hr>

## Filter

Mit Hilfe der Filter kannst du an vielen Stellen die Ausgabe verändern.

<h3>at_taxonomy_page_title</h3>
Mit diesem Filter kannst du den Titel einzelner Term-Seiten (Einträge einer Taxonomie) anpassen. Du kannst beispielsweise den Titel eines Terms anhand der ID (<mark>$term_id</mark>) anpassen, siehe Beispiel, oder eben ganze Taxonomien (<mark>$taxonomy</mark>) abfangen.

&nbsp;
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_taxonomy_page_title&#039;, &#039;at_set_taxonomy_page_title&#039;, 11, 3);
function at_set_taxonomy_page_title($title, $taxonomy, $term_id) {
	if($term_id == 55) {
		$title = &#039;Geräte von Asustor&#039;;
	}
	
	return $title;
}
?&gt;</code></pre>
&nbsp;
<h3>at_product_select_widget_query</h3>
Mit diesem Filter kannst du die Abfrage des "Produktauswahl"-Widgets anpassen.

Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_product_select_widget_query&#039;, &#039;at_set_product_select_widget_orderby&#039;, 11, 1);
function at_set_product_select_widget_orderby($args) {
	$args[&#039;orderby&#039;] = &#039;rand&#039;;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_set_filter_search_button_label</h3>
Mit diesem Filter kannst du die Bezeichnung des Filter Buttons (Page-Builder und Widget) anpassen.
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_set_filter_search_button_label&#039;, &#039;at_change_filter_search_button_label&#039;, 11, 4);
function at_change_filter_search_button_label($title) {
	$title = &#039;Suchen&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_filter_price_title</h3>
Mit diesem Filter kannst du den Titel des Preis-Feldes im Filter (Page-Builder oder Widget) anpassen.
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_filter_price_title&#039;, &#039;at_set_filter_price_title&#039;, 11, 4);
function at_set_filter_price_title($title) {
	$title = &#039;Preis / Monat&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_show_single_post_thumbnail</h3>
Standardmäßig wird auf der Beitrags-Detailseite das Beitragsbild nicht geladen. Wenn dies doch gewünscht ist, kann mit dem folgenden Filter die Ausgabe des Beitragsbildes auf der Detailseite aktiviert werden:
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_show_single_post_thumbnail&#039;, &#039;__return_true&#039;);
?&gt;</code></pre>
<h3>at_filter_rating_title</h3>
Mit diesem Filter kannst du den Titel des Bewertungs-Feldes im Filter (Page Builder oder Widget) anpassen.
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_filter_rating_title&#039;, &#039;at_set_filter_rating_title&#039;, 11, 4);
function at_set_filter_rating_title($title) {
	$title = &#039;Unsere Bewertung&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_filter_customfield_label</h3>
Mit diesem Filter kannst du den Text im Hover eines Nummerfeldes im Filter (Page-Builder oder Widget) anpassen. Es ist z.B. denkbar den Wert aus dem Feld "Anhängen" anzufügen.
<pre><code class="language-php">&lt;?php
add_filter(&#039;at_filter_customfield_label&#039;, &#039;at_set_filter_customfield_label&#039;, 11, 2);
function at_set_filter_customfield_label($title, $field_obj) {
	$title .= &#039; &#039; . $field_obj[&#039;append&#039;];
	
	return $title;
}
?&gt;</code></pre>
<h3>at_filter_price_label</h3>
Mit diesem Filter kannst du den Text im Hover des Preis-Feldes im Filter (Page Builder oder Widget) anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_filter_price_label&#039;, &#039;at_set_filter_price_label&#039;, 11, 1);
function at_set_filter_price_label($title) {
	$title .= &#039; €&#039;;
	
	return $title;
}
?&gt;
</code></pre>
<h3>at_product_page_title</h3>
Mit diesem Filter kannst du den Titel der Produkt-Archiv Seite anpassen.

Wir geben im Standard "<strong>Produkte</strong>" aus.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_page_title&#039;, &#039;at_set_product_archive_title&#039;, 11, 1);
function at_set_product_archive_title($title) {
	return __(&#039;Auswahl unserer Produkte&#039;, &#039;affiliatetheme&#039;);
}
?&gt;</code></pre>
<h3>at_product_compare_args</h3>
Mit diesem Filter kannst du die Query des Produktvergleiches anpassen. Somit kannst du z.B. die Ausgabe der Produkte anders Sortieren oder beschränken. Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_compare_args&#039;, &#039;at_set_product_compare_orderby&#039;, 11, 1);
function at_set_product_compare_orderby($args) {
	$args[&#039;order&#039;] = &#039;ASC&#039;;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_filter_rating_label</h3>
Mit diesem Filter kannst du den Text im Hover des Bewertungs-Feldes im Filter (Page-Builder oder Widget) anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_filter_rating_label&#039;, &#039;at_set_filter_rating_label&#039;, 11, 1);
function at_set_filter_rating_label($title) {
	$title .= &#039; Punkte&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_set_filter_customfield_first_label</h3>
Mit diesem Filter ist es möglich in einem Auswahlfeld die erste Option anzupassen. Denkbar wäre z.B. <strong>Bitte auswählen</strong>.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_filter_customfield_first_label&#039;, &#039;at_set_farbe_first_value&#039;, 11, 3);
function at_set_farbe_first_value($value, $name, $label) {
	if($label == &#039;Farbe&#039;) {
		$value = __(&#039;Farbe auswählen&#039;, &#039;affiliatetheme&#039;);
	}
	
	return $value;
}
?&gt;</code></pre>
<h3>at_set_post_related_query</h3>
Mit diesem Filter kannst du die Abfrage der "Ähnlichen Beiträge" in deinem Blog anpassen. Grundlegend könne alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_post_related_query&#039;, &#039;at_set_post_related_orderby&#039;, 11, 1);
function at_set_post_related_orderby($args) {
	$args[&#039;orderby&#039;] = &#039;rand&#039;;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_set_filter_taxonomy_first_label</h3>
Mit diesem Filter ist es möglich in einem Taxonomie-Auswahlfeld die erste Option anzupassen. Denkbar wäre z.B. <strong>Marke auswählen</strong>.

Der zusätzliche Parameter <mark>$tax</mark> gibt als Object die aktuelle Taxonomie zurück
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_filter_taxonomy_first_label&#039;, &#039;at_set_taxonomie_first_value&#039;, 11, 2);
function at_set_taxonomie_first_value($value, $tax) {
	if($tax-&gt;name == &#039;Marke&#039;) {
		$value = __(&#039;Marke auswählen&#039;, &#039;affiliatetheme&#039;);
	}
	
	return $value;
}
?&gt;
</code></pre>
<h3>at_set_product_compare_shortcode_query</h3>
Mit diesem Filter kannst du die Abfrage auf der des Product-Compare-Shortcodes anpassen. Es ist z.B. denkbar mit diesem Filter die Anzahl der Ergebnisse anzupassen. Grundlegend könne alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_product_compare_shortcode_query&#039;, &#039;at_set_product_compare_shortcode_posts_per_page&#039;, 11, 1);
function at_set_product_compare_shortcode_posts_per_page($args) {
	$args[&#039;posts_per_page&#039;] = 100;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_table_y_show_number_row</h3>
Mit diesem Filter kannst du die Ausgabe der ersten Zeile (Nummerierung) in einer Table-Y deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_y_show_number_row&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_set_shop_archive_query</h3>
Mit diesem Filter kannst du die Abfrage des Shop-Archvies anpassen. Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_shop_archive_query&#039;, &#039;at_set_shop_archive_query_orderby&#039;, 11, 1);
function at_set_shop_archive_query_orderby($args) {
	$args[&#039;orderby&#039;] = &#039;name&#039;;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_table_product_name_row_title</h3>
Mit diesem Filter kannst du für die Tabellen-Layouts (X und Y) den Titel der <strong>"Modell"</strong>-Spalte anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_y_product_name_row_title&#039;, &#039;at_set_product_name_row_title&#039;, 11, 4);
add_filter(&#039;at_table_x_product_name_row_title&#039;, &#039;at_set_product_name_row_title&#039;, 11, 4);
function at_set_product_name_row_title($title) {
	$title = &#039;Neuer Titel&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_show_product_page_title</h3>
Mit diesem Filter kannst du die Ausgabe der h1-Überschrift auf der Produkt-Archiv Seite vollständig deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_show_product_page_title&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_table_product_price_row_title</h3>
Mit diesem Filter kannst du für die Tabellen-Layouts (X und Y) den Titel der <strong>"Preis"</strong>-Spalte anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_product_price_row_title&#039;, &#039;at_set_product_price_row_title&#039;, 11, 4);
add_filter(&#039;at_table_y_product_price_row_title&#039;, &#039;at_set_product_price_row_title&#039;, 11, 4);
function at_set_product_price_row_title($title) {
	$title = &#039;Preis / Monat&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_table_x_hide_first_price</h3>
Mit diesem Filter kannst du den ersten Preis im Tabellen-Layout-X deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_hide_first_price&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_table_x_hide_second_price</h3>
Mit diesem Filter kannst du den zweiten Preis im Tabellen-Layout-X deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_hide_second_price&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_table_y_hide_price</h3>
Mit diesem Filter kannst du den Preis im Tabellen-Layout-Y deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_y_hide_price&#039;, &#039;__return_false&#039;);
?&gt;
</code></pre>
<h3>at_set_product_related_query</h3>
Mit diesem Filter kannst du die Abfrage der "Ähnlichen Produkte" anpassen.

Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_product_related_query&#039;, &#039;at_set_product_related_orderby&#039;, 11, 1);
function at_set_product_related_orderby($args) {
	$args[&#039;orderby&#039;] = &#039;rand&#039;;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_table_x_hide_rating</h3>
Mit diesem Filter kannst du die Bewertung im Tabellen-Layout-X deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_hide_rating&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_set_product_filter_query</h3>
Mit diesem Filter kannst du die Abfrage auf der Filter-Ergbenis Seite anpassen. Es ist z.B. denkbar mit diesem Filter die Anzahl der Ergebnisse anzupassen. Grundlegend könne alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_product_filter_query&#039;, &#039;at_set_product_filter_posts_per_page&#039;, 11, 1);
function at_set_product_filter_posts_per_page($args) {
	$args[&#039;posts_per_page&#039;] = 100;
	
	return $args;
}
?&gt;</code></pre>
<h3>at_table_y_hide_rating</h3>
Mit diesem Filter kannst du die Bewertung im Tabellen-Layout-Y deaktivieren.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_y_hide_rating&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_table_product_rating_row_title</h3>
Mit diesem Filter kannst du für die Tabellen-Layouts (X und Y) den Titel der <strong>"Bewertung"</strong>-Spalte anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_product_rating_row_title&#039;, &#039;at_set_product_rating_row_title&#039;, 11, 1);
add_filter(&#039;at_table_y_product_rating_row_title&#039;, &#039;at_set_product_rating_row_title&#039;, 11, 1);
function at_set_product_rating_row_title($title) {
	$title = &#039;Unsere Bewertung&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_product_button</h3>
Mit diesem Filter kannst du die Ausgabe der Buttons steuern. Denkbares Szenario wäre es den Kauf-Button für bestimmte Produkte auf bestimmten Seiten auszublenden. Es ist nahezu alles möglich, als Übergabe liefern wir den aktuellen Text (<code>$text</code>), die aktuelle Produkt-ID (<code>$post_id</code>) sowie die aktuelle Position (<code>$pos</code>) z.B. Details-Button (<code>$pos == &#039;detail&#039;</code>) oder Kaufen-Button (<code>$pos == &#039;buy&#039;</code>).
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_button&#039;, &#039;at_hide_product_button&#039;, 11, 3);
function at_hide_product_button($text, $post_id, $pos) {
	if(is_tax() &amp;amp;&amp;amp; $pos == &#039;buy&#039;) {
		return false;
	}

	return $text;
}
?&gt;</code></pre>
<h3>at_set_product_shortcode_query</h3>
Mit diesem Filter kannst du die Abfrage des Produkt-Shortcodes anpassen. Es ist z.B. denkbar mit diesem Filter die Reihenfolge anzupassen. Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter( &#039;at_set_product_shortcode_query&#039;, &#039;at_set_product_shortcode_query_order&#039;, 11, 1);
function at_set_product_shortcode_query_order( $query ) {
	$args[&#039;orderby&#039;] = &#039;rand&#039;;

	return $args;
}
?&gt;</code></pre>
<h3>at_set_step_value</h3>
Neben den min. sowie max. Werten gibt es auch die Schrittweite in Nummer-Feldern. Diese kannst du mit diesem Filter anpassen.

In diesem Beispiel passen wir die Schrittweite des Preis-Feldes an.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_step_value&#039;, &#039;at_change_step_value&#039;, 11, 4);
function at_change_step_value($value, $min, $max, $field) {
	if($field == &#039;price&#039;) {
		return &#039;100&#039;;
	}
	
	return $values;
}
?&gt;</code></pre>
<h3>at_set_min_max_value</h3>
Wir berechnen automatisch den min. sowie max. Wert eines Feldes im Filter. Wenn du diese Werte überschreiben willst, kannst du diesen Filter nutzen.

In diesem Beispiel passen wir die Werte des Preis-Feldes an. Du kannst diesen Filter auf alle Felder des Typs "Nummer" ausführen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_min_max_value&#039;, &#039;at_change_min_max_value&#039;, 11, 3);
function at_change_min_max_value($values, $key, $posttype) {
	if($key == &#039;price&#039;) {
		$values[0]-&gt;min = 25;
		$values[0]-&gt;max = 500;
	}
	
	return $values;
}
?&gt;</code></pre>
<h3>at_table_product_review_row_title</h3>
Mit diesem Filter kannst du für die Tabellen-Layouts (X und Y) den Titel der <strong>"Testergebnis"</strong>-Spalte anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_table_x_product_review_row_title&#039;, &#039;at_set_product_review_row_title&#039;, 11, 1);
add_filter(&#039;at_table_y_product_review_row_title&#039;, &#039;at_set_product_review_row_title&#039;, 11, 1);
function at_set_product_review_row_title($title) {
	$title = &#039;Unser Testergebnis&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_mobile_table_fallback</h3>
Im Normalfall werden für mobile Geräte alle, über den Produkt-Shortcode ausgelieferten, Tabellen in eine Listenansicht umgewandelt, da diese besser zu bedienen sind. Wenn du diese Funktion deaktivieren willst, kannst du die folgende Funktion nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_mobile_table_fallback&#039;, &#039;__return_false&#039;);
?&gt;</code></pre>
<h3>at_set_navigation_brand</h3>
Sollte kein Logo hochgeladen sein, wird als Fallback der Blogname verwendet (<mark>Einstellungen</mark> &gt; <mark>Allgemein</mark>). Wenn man die Webseite auf dem Handy aufruft wird ebenfalls neben dem klassischen Burger-Icon für die Navigation auch der Blogname ausgegeben. Möchte man hier einen anderen Text ausgeben (z.B. Navigation), kann man das mit der folgenden Funktion lösen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_navigation_brand&#039;, &#039;at_set_custom_navigation_brand&#039;, 10, 1);
function at_set_custom_navigation_brand($value) {
	if(wp_is_mobile()) {
		$value = &#039;Navigation&#039;;
	}
	
	return $value;
}
?&gt;</code></pre>
In dem Fall wird der Wert nur für mobile Geräte geladen.
<h3>at_product_tab_description_title</h3>
Mit diesem Filter kannst du den Titel des "Beschreibung"-Tabs anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_tab_description_title&#039;, &#039;at_set_product_tab_description_title&#039;, 11, 1);
function at_set_product_tab_description_title($title) {
	$title = &#039;Weitere Details&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_set_import_dashboard_capabilities</h3>
Der Menü-Punkt <mark>Import</mark> wird im Standard nur für Administratoren angezeigt - wenn Ihr das ändern möchtet, könnt Ihr folgende Funktion nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_import_dashboard_capabilities&#039;, &#039;at_set_custom_import_dashboard_capabilities&#039;, 10, 1);
function at_set_custom_import_dashboard_capabilities($cap) {
	$cap = &#039;edit_pages&#039;;
	
	return $cap;
}
?&gt;</code></pre>
Der Wert <mark>$cap</mark> entspricht der entsprechenden WordPress-Capability, diese könnt Ihr hier entnehmen:

<a href="https://codex.wordpress.org/Roles_and_Capabilities" target="_blank" rel="nofollow noopener">Roles_and_Capabilities</a>

In diesem Fall können auch Redakteure den Menü-Punkt <mark>Import</mark> sehen.
<h3>at_social_cache_new_posts</h3>
Die Signale der Sozialen Netzwerke werden im Standard für neue Beiträge (nicht älter als 30 Tage) bis zu 15 Minuten gecached. Diese Zeit kann angepasst werden, dazu folgenden Filter nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_social_cache_new_posts&#039;, &#039;at_change_social_cache_new_posts&#039;, 10, 1);
function at_change_social_cache_new_posts($interval) {
    return 2 * HOUR_IN_SECONDS;
}
?&gt;</code></pre>
In diesem Fall gilt der Cache für 2 Stunden.

Der Rückgabewert bestimmt die Dauer. Der eigentliche Wert wird in Sekunden gemessen. Ist die Rückgabe "10", ist die Gültigkeit des Cached bei genau 10 Sekunden. Es gibt verschiedene vordefinierte Konstanten (z.B. HOUR_IN_SECONDS) von WordPress, welche genutzt werden können:

MINUTE_IN_SECONDS = 60 (seconds)
HOUR_IN_SECONDS = 60 * MINUTE_IN_SECONDS
DAY_IN_SECONDS = 24 * HOUR_IN_SECONDS
WEEK_IN_SECONDS = 7 * DAY_IN_SECONDS
YEAR_IN_SECONDS = 365 * DAY_IN_SECONDS

Weitere Informationen gibt es <a href="https://codex.wordpress.org/Transients_API" target="_blank" rel="noopener">hier</a>.
<h3>at_product_tab_related_title</h3>
Mit diesem Filter kannst du den Titel des "Ähnliche Produkte"-Tabs anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_tab_related_title&#039;, &#039;at_set_product_tab_related_title&#039;, 11, 1);
function at_set_product_tab_related_title($title) {
	$title = &#039;Weitere Produkte&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_social_cache_old_posts</h3>
Die Signale der Sozialen Netzwerke werden im Standard für ältere Beiträge (älter als 30 Tage) bis zu 12 Stunden gecached. Diese Zeit kann angepasst werden, dazu folgenden Filter nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_social_cache_old_posts&#039;, &#039;at_change_social_cache_old_posts&#039;, 10, 1);
function at_change_social_cache_old_posts($interval) {
    return 18 * HOUR_IN_SECONDS;
}
?&gt;</code></pre>
In diesem Fall gilt der Cache für 18 Stunden.

Der Rückgabewert bestimmt die Dauer. Der eigentliche Wert wird in Sekunden gemessen. Ist die Rückgabe "10", ist die Gültigkeit des Cached bei genau 10 Sekunden. Es gibt verschiedene vordefinierte Konstanten (z.B. HOUR_IN_SECONDS) von WordPress, welche genutzt werden können:

MINUTE_IN_SECONDS = 60 (seconds)
HOUR_IN_SECONDS = 60 * MINUTE_IN_SECONDS
DAY_IN_SECONDS = 24 * HOUR_IN_SECONDS
WEEK_IN_SECONDS = 7 * DAY_IN_SECONDS
YEAR_IN_SECONDS = 365 * DAY_IN_SECONDS

Weitere Informationen gibt es <a href="https://codex.wordpress.org/Transients_API" target="_blank" rel="noopener">hier</a>.
<h3>at_page_cloaker_link</h3>
Dieser Filter bietet die Möglichkeit die URL, auf welche der Cloaker gerade umleitet, anzupassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_page_cloaker_link&#039;, &#039;at_page_cloaker_custom_link&#039;, 10, 3);
function at_page_cloaker_custom_link($url, $post_id, $shop_id) {
	if($post_id = 123) {
		return &#039;http://www.google.de/&#039;;
	}
}
?&gt;</code></pre>
In diesem Beispiel würde der Cloaker für das Produkt mit der ID 123 auf Google weiterleiten.
<h3>at_page_cloaker_wait_time</h3>
Dieser Filter steuert die "Wartezeit" auf der Cloaker-Seite.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_page_cloaker_wait_time&#039;, &#039;at_page_cloaker_custom_wait_time&#039;, 10, 3);
function at_page_cloaker_custom_wait_time($time, $post_id, $shop_id) {
	return 0;
}
?&gt;</code></pre>
Dieses Beispiel setzt die Wartezeit auf 0, man wird also direkt weitergeleitet.
<h3>at_product_tab_accessories_title</h3>
Mit diesem Filter kannst du den Titel des "Zubehör"-Tabs anpassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_tab_accessories_title&#039;, &#039;at_set_product_tab_accessories_title&#039;, 11, 1);
function at_set_product_tab_accessories_title($title) {
	$title = &#039;Passend zum Artikel&#039;;
	
	return $title;
}
?&gt;</code></pre>
<h3>at_render_product_fields</h3>
<div class="alert alert-info">

Hallo zusammen,

mit der neuen Version (1.5.1) wird der folgende Filter: at_render_product_fields komplett entfernt. Durch die neue optimierte Struktur haben wir einige alte Filter entfernt. Wenn Ihr diesen Filter nutzt, könnt ihr alternativ folgenden ACF FIlter nutzen:

https://www.advancedcustomfields.com/resources/acfformat_value/

Wenn Ihr Hilfe bei der Umstellung von dem alten auf den neuen benötigt, sagt uns kurz Bescheid. Wir helfen gerne.

</div>
Dieser Filter ist etwas komplexer aber sehr mächtig. Du kannst die Ausgabe der Produkteigenschaften komplett anpassen. Wir haben den Code kommentiert um dir den Umgang zu erleichtern.

In diesem Beispiel fangen wir das Feld <mark>wlan</mark> ab, schauen ob es den Wert <mark>NOPE</mark> besitzt und ersetzen den Wert mit einem anderen, denkbar wäre z.B. ein Font-Awesome Icon. Das Ganze ist auf die Ausgabe der Felder in Tabellen beschränkt.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_render_product_fields&#039;, &#039;at_set_wlan_field_value&#039;, 11, 3);
function at_set_wlan_field_value($fields, $post_id, $pos) {
	if($pos == &#039;table&#039;) { // Nur in der Tabelle
		if(isset($fields[&#039;wlan&#039;])) { // Feld abfangen
			if($fields[&#039;wlan&#039;][&#039;value&#039;] == &#039;NOPE&#039;) { // Wert abfangen
				$fields[&#039;wlan&#039;][&#039;value&#039;] = &#039;Neuer Wert&#039;; // Neuer Wert
			} 
		}
	}
	
	return $fields;
}
?&gt;</code></pre>
<h3>at_set_product_taxonomy_query</h3>
Mit diesem Filter kannst du die Abfrage auf einer Term-Seite (Eintrag einer Taxonomie) anpassen.

Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_product_taxonomy_query&#039;, &#039;at_set_product_taxonomy_orderby&#039;, 11, 3);
function at_set_product_taxonomy_orderby($args, $taxonomy, $term_id) {
	if($taxonomy[&#039;slug&#039;] == &#039;marke&#039;) {
		$args[&#039;orderby&#039;] = &#039;rand&#039;;
	}
	
	return $args;
}
?&gt;</code></pre>
<h3>at_product_fields_false_value</h3>
Mit diesem Filter ist es möglich den "Nein"-Wert aller Felder für ein Produkt zu überschreiben.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_product_fields_false_value&#039;, &#039;at_set_false_value&#039;, 11, 2);
function at_set_false_value($value, $post_id) {
	if($post_id == 3044) {
		return &#039;NEIN&#039;;
	}
	
	return $value;
}
?&gt;</code></pre>
<h3>at_set_product_archive_query</h3>
Mit diesem Filter kannst du die Abfrage auf der Produkt-Archiv Seite anpassen. Es ist z.B. denkbar mit diesem Filter die Reihenfolge anzupassen. Grundlegend können alle Befehle die eine <a title="WP Dokumentation: WP Query Parameters" href="https://codex.wordpress.org/Class_Reference/WP_Query#Parameters" target="_blank" rel="noopener">WP-Query unterstützt</a> verarbeitet werden.

Der zusätzliche Parameter <mark>$layout</mark> gibt an welches Layout im Shortcode verwendet wird.
<pre><code class="language-">&lt;?php
add_filter( &#039;at_set_product_archive_query&#039;, &#039;at_set_product_archive_order&#039;, 11, 2);
function at_set_product_archive_order( $query, $layout ) {
	$args[&#039;orderby&#039;] = &#039;rand&#039;;

	return $args;
}
?&gt;</code></pre>
<h3>at_set_filter_price_instructions</h3>
Um eine Anweisung bzw. einen Hinweis für deine Besucher unter dem "Preis"-Feld im Filter hinzuzufügen, kannst du den folgenden Filter nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_filter_price_instructions&#039;, &#039;at_set_own_filter_price_instruction&#039;, 10, 1);
function at_set_own_filter_price_instruction($output) {
	$output = &#039;Lorem ipsum dolor akismet.&#039;;

	return $output;
}
?&gt;</code></pre>
<h3>at_post_thumbnail_placeholder</h3>
[alert style="info"]Am 30.01.2017 kam mit der Theme Version 1.4.4 (Changelog) eine Funktion um die im Backend um Platzhalter zu definieren. Diese Einstellung findest du unter <strong>Optionen » Allgemein » Platzhalter.</strong> Weitere Informationen zum Platzhalter gibt's hier.[/alert]

Mit diesem Filter ist es möglich die Standard-Placeholder Bilder im Theme anzupassen.
<pre><code class="language-">&lt;?php
add_filter(&#039;at_post_thumbnail_placeholder&#039;, &#039;at_set_new_placeholder&#039;, 11, 4);
function at_set_new_placeholder($url, $post_id, $size, $args) {
	if($size == &#039;at_thumbnail&#039;) {
		$url = &#039;https://placeholdit.imgix.net/~text?txtsize=34&amp;txt=360%C3%97189&amp;w=360&amp;h=189&#039;;
	}
	
	return $url;
}
?&gt;</code></pre>
So hast du die Möglichkeit für jede Größe ein eigenes Placeholder-Bild zu hinterlegen. Du musst einfach nur die URL anpassen. Du kannst das auch für einzelne Produkte via <code>$post_id</code> steuern.

Eine Liste aller aktuell definierten Größen im Theme:
<table class="table">
<thead>
<tr>
<th>Name</th>
<th>Größe (in px)</th>
</tr>
</thead>
<tbody>
<tr>
<td>product_tiny</td>
<td>50 x 50</td>
</tr>
<tr>
<td>product_table</td>
<td>100 xauto</td>
</tr>
<tr>
<td></td>
<td>150 x 150</td>
</tr>
<tr>
<td>product_list</td>
<td>162 x 162</td>
</tr>
<tr>
<td>product_grid</td>
<td>262 x 262</td>
</tr>
<tr>
<td>at_thumbnail_9</td>
<td>263 x 138</td>
</tr>
<tr>
<td>at_thumbnail</td>
<td>360 x186</td>
</tr>
<tr>
<td>product_gallery</td>
<td>360 x 360</td>
</tr>
<tr>
<td>at_large_9</td>
<td>848 x 446</td>
</tr>
<tr>
<td>at_large</td>
<td>1140 x 600</td>
</tr>
</tbody>
</table>
<h3>at_set_filter_rating_instructions</h3>
Um eine Anweisung bzw. einen Hinweis für deine Besucher unter dem "Bewertung"-Feld im Filter hinzuzufügen, kannst du den folgenden Filter nutzen:
<pre><code class="language-">&lt;?php
add_filter(&#039;at_set_filter_rating_instructions&#039;, &#039;at_set_own_filter_rating_instruction&#039;, 10, 1);
function at_set_own_filter_rating_instruction($output) {
	$output = &#039;Lorem ipsum dolor akismet.&#039;;

	return $output;
}
?&gt;</code></pre>

<hr>

## Actions

Mit Hilfe der Actions kannst du an vielen Stellen die Inhalte hinzufügen.

<h3>at_page_cloaker_after_content</h3>
Mit Hilfe dieser Action kannst du bestimmte Inhalte / Funktionen NACH dem Inhalt der Cloaker-Seite ausgeben
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_page_cloaker_after_content&#039;, &#039;at_page_cloaker_after_custom_content&#039;);
	function at_page_cloaker_after_custom_content() {
		echo &#039;Nach dem Inhalt&#039;;
	}
?&gt;</code></pre>
<h3>at_notices</h3>
Mit Hilfe dieser Action kannst du den Bereich vor dem Teaser bzw. direkt nach der Navigation ansteuern.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_notices&#039;, &#039;at_own_notices&#039;);
	function at_own_notices() {
		echo &#039;Dieser Inhalt wird unmittelbar vor dem Teaser bzw. nach der Navigation ausgegeben&#039;;
	}
?&gt;</code></pre>
<h3>at_product_grid_after_buttons</h3>
Mit Hilfe dieser Action ist es möglich in der Grid-Ansicht nach der Ausgabe der Buttons eigenen Inhalt einzufügen.
<pre><code class="language-php">&lt;?php
add_action(&#039;at_product_grid_after_buttons&#039;, &#039;at_add_review_button&#039;);
function at_add_review_button() {
	$product_shops = get_field(&#039;product_shops&#039;, $post-&gt;ID);

	if($product_shops[0][&#039;portal&#039;] == &#039;amazon&#039;) {
		$asin = $product_shops[0][&#039;amazon_asin&#039;];
		$amazon_country = get_option(&#039;amazon_country&#039;);
		$amazon_tag = get_option(&#039;amazon_partner_id&#039;);

		echo &#039;&lt;a class=&quot;btn btn-default btn-block&quot; style=&quot;margin-top: 10px;&quot; href=&quot;http://www.amazon.&#039; . $amazon_country . &#039;/product-reviews/&#039; . $asin . &#039;/?tag=&#039; . $amazon_tag . &#039;&quot; target=&quot;_blank&quot; rel=&quot;nofollow&quot;&gt;Kundenrezensionen&lt;/a&gt;&#039;;
	}
}
?&gt;</code></pre>
In diesem Beispiel wird ein Button zu den Kundenrezensionen auf Amazon verlinkt, sofern das Produkt eine ASIN besitzt und im Portal Amazon zugeordnet ist.
<h3>at_product_before_price_hint</h3>
Mit Hilfe dieser Action kannst du vor der Ausgabe des Preis-Hinweises eines Produktes eigenen Inhalt einfügen.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_product_before_price_hint&#039;, &#039;at_add_product_before_price_hint&#039;);
	function at_add_product_before_price_hint() {
		echo &#039;Vor dem Hinweis&#039;;
	}
?&gt;</code></pre>
Denkbar wäre es z.B. ein Eigenes Feld hier auszugeben um z.B. den Grundpreises eines Produktes abzubilden.
<h3>at_before_content</h3>
Mit Hilfe dieser Action kannst du den Bereich nach dem Teaser bzw. den Breadcrumbs im Header (sofern aktiviert) ansteuern.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_before_content&#039;, &#039;at_add_before_content&#039;);
	function at_add_before_content() {
		echo &#039;Dieser Inhalt wird direkt nach dem Teaser bzw. den Breadcrumbs im Header ausgegeben&#039;;
	}
?&gt;</code></pre>
<h3>at_product_grid_hover_before_buttons</h3>
Mit Hilfe dieser Action ist es möglich in der Grid-Hover-Ansicht vor der Ausgabe der Buttons eigenen Inhalt einzufügen.

Anwendung: siehe <strong>at_product_grid_before_buttons</strong>
<h3>at_after_content</h3>
Mit Hilfe dieser Action kannst du den Bereich nach dem Teaser bzw. den Breadcrumbs (sofern aktiviert) ansteuern.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_after_content&#039;, &#039;at_add_after_content&#039;);
	function at_add_after_content() {
		echo &#039;Dieser Inhalt wird vor dem Footer bzw. den Breadcrumbs im Footer ausgegeben&#039;;
	}
?&gt;</code></pre>
<h3>at_product_after_price_hint</h3>
Mit Hilfe dieser Action kannst du nach Ausgabe des Preis-Hinweises eines Produktes eigenen Inhalt einfügen.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_product_after_price_hint&#039;, &#039;at_add_product_after_price_hint&#039;);
	function at_add_product_after_price_hint() {
		echo &#039;Nach dem Hinweis&#039;;
	}
?&gt;</code></pre>
Denkbar wäre es z.B. ein Eigenes Feld hier auszugeben um z.B. den Grundpreises eines Produktes abzubilden.
<h3>at_product_grid_before_buttons</h3>
Mit Hilfe dieser Action ist es Möglich in der Grid-Ansicht vor der Ausgabe der Buttons eigenen Inhalt einzufügen.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_product_grid_before_buttons&#039;, &#039;at_product_grid_before_buttons&#039;);
	function at_product_grid_before_buttons() {
		echo &#039;Vor den Buttons&#039;;
	}
?&gt;</code></pre>
<h3>at_product_grid_hover_after_buttons</h3>
Mit Hilfe dieser Action ist es möglich in der Grid-Hover-Ansicht nach der Ausgabe der Buttons eigenen Inhalt einzufügen.

Anwendung: siehe <strong>at_product_grid_after_buttons</strong>
<h3>at_product_list_after_buttons</h3>
Mit Hilfe dieser Action ist es möglich in der Listen-Ansicht nach der Ausgabe der Buttons eigenen Inhalt einzufügen.

Anwendung: siehe <strong>at_product_grid_after_buttons</strong>
<h3>at_page_cloaker_before_content</h3>
Mit Hilfe dieser Action kannst du bestimmte Inhalte / Funktionen VOR dem Inhalt der Cloaker-Seite ausgeben.
<pre><code class="language-php">&lt;?php
	add_action(&#039;at_page_cloaker_before_content&#039;, &#039;at_page_cloaker_before_custom_content&#039;);
	function at_page_cloaker_before_custom_content() {
		echo &#039;Vor dem Inhalt&#039;;
	}
?&gt;</code></pre>
<h3>at_product_list_before_buttons</h3>
Mit Hilfe dieser Action ist es möglich in der Listen-Ansicht vor der Ausgabe der Buttons eigenen Inhalt einzufügen.

Anwendung: siehe <strong>at_product_grid_before_buttons</strong>
# Beispielanfragen

### Wieviele unserer Zeitschriften werden durch die DFG finanziert?
### Welche Titel und Pakete beziehen wir über das Sachsenkonsortium?
* funktioniert nicht, contractItem hat keine bibrm:contractItemOf Property
* [https://gist.github.com/nucknorris/8543346bc8c03a567972](https://gist.github.com/nucknorris/8543346bc8c03a567972)

### Welche Titel werden aus einem bestimmten Budget, zum Beispiel Medizin, finanziert?

### Welche Datenbanken werden mischfinanziert (siehe Vertragsdatenbank)?
### Zeige alle Zeitschriften des Springer Verlages, die durch Cross-Access verfügbar sind
* ist cross-access bisher abgebildet?

### Liste aller Titel, deren ISSN in mehreren Verträgen (Paketen) enthalten sind
### Liste aller Titel, die in Grundverträgen enthalten sind
### Zeige die Gegenstände eines Vertrags, getrennt nach Zeitschriften und Paketen
### Wieviele Verträge haben Pakete?
* geht bis auf den count
* [gist](https://gist.github.com/nucknorris/827dc7470def6042739c)

### Welche Verträge haben ein Ersterwerbungsdatum vor dem Jahr 2000?
* funktioniert
* [gist](https://gist.github.com/nucknorris/734bc642beba4480207e)

### Welche Verträge müssen spätestens bis zum 31.10.14 gekündigt werden?
* wie vorherige Frage nur mit Vertragsjahresdaten und Vertragsende

### Welche Verträge haben das Budget Elektronische Medien/FM Klinik?
### Wo tritt AAAS als Lizenzgeber auf?
* Ist nur möglich wenn ich weiß, dass AAAS nur als Lizenzgeber bei Vertragsbasisdaten vorkommen kann. Ein generelles "wo überall" ist nicht möglich.
* [gist](https://gist.github.com/nucknorris/ed715fbe9fbcc459a6a5)

### Wieviele Verträge haben einen Rechnungspreis über 15000€?
* Funktioniert, ähnlich wie bei Datum mit Filter

### Requests
* Bessere Visuelle Abgrenzung der Subjekte. Vor allem wenn zwei Subjekte hinzugefügt werden kann man nicht mehr erkennen welches welches ist. Ein dezenter Schatten würde sicherlich helfen. Ich könnte mir sehr gut Google Now style cards vorstellen, so z.B.: http://codepen.io/bennettfeely/pen/Ftczh (aber bitte ohne Animationen)

### Bugs
* Sprache stellt sich ständig auf Englisch zurück (z.b. nach reload oder nach "Arbeitsfläche leeren"
* Subjektfeld bleibt nach Auswahl oft leer
* wenn man eine neues Subjekt anlegt kann dies nicht direkt bei "Liste alle" ausgewählt werden. Nach einem Export und anschließendem Neuladen ging es dann.
* nach Click auf Eigenschaft löschen wird die Eigenschaft zwar intern gelöscht, bleibt meistens aber sichbar, oftmals kann sie auch gar nicht gelöscht werden (js error http://hastebin.com/tafecufiro.rb)
* nachdem Subjekt gelöscht wird und die Seite neu geladen wurde ist das Subjekt wieder da
* wenn man eine Arbeitsfläche leert und neulädt ist alles wieder da. Selbst wenn man dazwischen ein json geladen hat wird die vorherige Arbeitsfläche wiederhergestellt
* reload in der result-Ansicht bringt einen leeren Screen
* wie kann man den GSB zurücksetzen? Sämtliche Caches löschen bringt nichts. 
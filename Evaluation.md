# Allgemeines
* "Füge passendes Subjekt hinzu"-Popup: Range wird nicht beachtet
* wenn man einmal eine Sprache ausgewählt hat, dann hat man keine Möglichkeit mehr, das wieder rückgängig zu machen.
* "optional" sollte besser ersichtlich sein (z.B. gestrichelter Pfeil)
*  

# Beispielanfragen

## Finanzierung und Vertragspartner

**1. Wieviele unserer Zeitschriften werden durch die DFG finanziert?**
	* organization-name fehlt (Mglw. durch union lösbar?

**2. Welche Verträge haben das Budget Elektronische Medien/FM Klinik?**

**3. Welche Titel werden aus einem bestimmten Budget, zum Beispiel Medizin, finanziert?**

**4. Welche Datenbanken werden mischfinanziert (siehe Vertragsdatenbank)?**

**5. Wieviele Verträge haben einen Rechnungspreis über 15000€?**
* Funktioniert, ähnlich wie bei Datum mit Filter

**6. Wo tritt AAAS als Lizenzgeber auf?**
* Ist nur möglich wenn ich weiß, dass AAAS nur als Lizenzgeber bei Vertragsbasisdaten vorkommen kann. Ein generelles "wo überall" ist nicht möglich.
* [gist](https://gist.github.com/nucknorris/ed715fbe9fbcc459a6a5)

**7. Welche Titel und Pakete beziehen wir über das Sachsenkonsortium?**
* wieder Union-Problem (contractItemOf fehlt)


## Daten und Fristen

**1. Welche Verträge haben ein Ersterwerbungsdatum vor dem Jahr 2000?**
* funktioniert
* [gist](https://gist.github.com/nucknorris/734bc642beba4480207e)

**2. Welche Verträge müssen spätestens bis zum 31.10.14 gekündigt werden?**
* wie vorherige Frage nur mit Vertragsjahresdaten und Vertragsende


## Titel und Inhalte

**1. Welche Titel sind im geichen Lizenzzeitraum in mehreren Verträgen enthalten?**

**2. Welche Titel wurden im Jahr 2015 neu lizenziert, also 2014 noch nicht?**

**3. Welche Zeitschriftenverträge sind Einzelverträge über nur eine Zeitschrift?**

**4. Wieviele Verträge aus dem Jahr 2015 haben Pakete und wie viele aus dem Jahr 2014?**
* geht bis auf den count
* [gist](https://gist.github.com/nucknorris/827dc7470def6042739c)
* Achtung: Frage nachträglich um die Lizenzierungszeiträume ergänzt


## Verfügbarkeit und Nutzungsbedingungen

**1. Welche Zeitschriften des Springer Verlages sind 2015 durch Cross-Access verfügbar**
* ist cross-access bisher abgebildet?


# Requests
* Bessere Visuelle Abgrenzung der Subjekte. Vor allem wenn zwei Subjekte hinzugefügt werden kann man nicht mehr erkennen welches welches ist. Ein dezenter Schatten würde sicherlich helfen. Ich könnte mir sehr gut Google Now style cards vorstellen, so z.B.: http://codepen.io/bennettfeely/pen/Ftczh (aber bitte ohne Animationen)


# Bugs
* Sprache stellt sich ständig auf Englisch zurück (z.b. nach reload oder nach "Arbeitsfläche leeren"
* Subjektfeld bleibt nach Auswahl oft leer
* wenn man eine neues Subjekt anlegt kann dies nicht direkt bei "Liste alle" ausgewählt werden. Nach einem Export und anschließendem Neuladen ging es dann.
* nach Click auf Eigenschaft löschen wird die Eigenschaft zwar intern gelöscht, bleibt meistens aber sichbar, oftmals kann sie auch gar nicht gelöscht werden (js error http://hastebin.com/tafecufiro.rb)
* nachdem Subjekt gelöscht wird und die Seite neu geladen wurde ist das Subjekt wieder da
* wenn man eine Arbeitsfläche leert und neulädt ist alles wieder da. Selbst wenn man dazwischen ein json geladen hat wird die vorherige Arbeitsfläche wiederhergestellt
* reload in der result-Ansicht bringt einen leeren Screen
* wie kann man den GSB zurücksetzen? Sämtliche Caches löschen bringt nichts. 
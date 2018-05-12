# Willkommen im KalenderApdater Wiki

## Sicherheit

Bei der Entwicklung stellte sich das Problem, dass die Zugangsdaten gespeichert werden müssen. Es wurden unterschiedliche Möglichkeiten zum Sicheren speichern dieser sensiblen Daten untersucht. Es konnte aber keine Möglichkeit gefunden werden welche die folgenden Anforderungen erfüllte:
* Kein Zugriff von Drittapps
* Keine speziellen Interaktionen mit einem Server
* Vertretbarer Aufwand
* Kein "rumbasteln" mit Methoden die eigentlichen nicht für diesen Anwendungsfall vorgesehen sind

Aus diesen Gründen werden Kennwort und Nutzername momentan relativ unsicher in den Preferences gespeichert. Mit der Einstellung "MODE_PRIVAT" wird angenommen, dass (bei einem nicht gerooteten Gerät) für den Zugriff auf diese Daten ein physischer Zugriff auf das Gerät benötigt wird. In diesem Fall versagen aber auch alle anderen Speichermethoden.
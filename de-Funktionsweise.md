Language: [[en|en Functionality]], [[de|de Funktionsweise]]

Injections, Exploits, Viren, Malware, Hacks – ein gemeinsamer Nenner: Hinterhältig eingeschleuster Code. Und dieser Code hat nur eine einzige Aufgabe als Ziel gesetzt bekommen: Ausgeführt zu werden!

Durch ausgetrickste Techniken wird jede nur erdenkliche Möglichkeit genutzt, den implantierten Code und die ausgeführte Tätigkeit samt Resultaten unkenntlich zu machen – die Trickkiste der Angreifer ist bodenlos und vielfältig. Als Blogger hat man es außergewöhnlich schwer: Wird man ungewollt zum Opfer einer Attacke, so bekommt man die schwerwiegende Infizierung und die fiese Ausnutzung des Blogs nicht immer zeitnah mit.

Kaum ein Blogbetreiber inspiziert den Quelltext seiner Seiten in regelmäßigen Zeitabschnitten, um eventuell automatisch eingefügte, aber nicht selten ausgeblendete Links zu Erotik- und Casino-Seiten zu lokalisieren. Auch die Templates auf dem FTP-Server werden kaum bis nie einer optischen Kontrolle unterzogen – ist eine Datei vom Virus befallen, würde die Modifizierung durch Dritte erst eine Zeit später auffallen, wenn überhaupt.

Zusammengefasst: Eingeschleuste Schädlinge verstecken sich und ihre Arbeit. Dadurch agieren sie über eine längere Zeitspanne unentdeckt und ungestört. Dadurch richten sie gewaltigen Schaden an.

###Frühwarnsystem für WordPress###
Nun gut, die Tragödie ist geschildert und verstanden: Der Schaden wäre enorm, wenn nicht sofort nach dem Eingriff bzw. Angriff reagiert wird. Doch wie aktiv werden, wenn man als Blogbetreiber von der getätigten Infektion nichts mitkriegt – schließlich kündigt sich die Aktion nicht an? Genau bei diesem Problem leistet das erste AntiViren-Plugin für WordPress eine grandiose und unerlässliche Hilfe: [AntiVirus für WordPress](http://wpantivirus.de/) prüft relevante Template-Dateien auf möglicherweise injizierten Code. Wahlweise manuell oder automatisch im Hintergrund.

Nach dem Aktivieren des AntiVirus für WordPress lässt sich die Funktionalität des Plugins in Anspruch nehmen. Die unter Einstellungen verfügbare Checkbox schaltet automatische Kontrollabläufe scharf: Einmal täglich werden Templates des verwendeten WordPress-Theme auf bösartige Abschnitte gescannt, bei Verdacht bekommt der Administrator des Blogs eine Benachrichtigung per E-Mail zugeschickt. Alternativ kann eine beliebige E-Mail-Adresse hinterlassen werden.

![Automatischer Check im AntiVirus für WordPress](https://github.com/pluginkollektiv/assets/blob/master/antivirus/images/antivirus-automatischer-check.png)
_Automatischer Check im AntiVirus für WordPress_

###Manuelle Prüfung###
Die händisch angestoßene Untersuchung liest alle Theme-Dateien sofort ein und wertet den Inhalt gleichzeitig aus. Das Ergebnis ist eine Liste an Dateien, die dem Check unterzogen worden sind. Bei der Ausgabe spielen Farben eine bedeutende, jedoch selbsterklärende Rolle: Grün steht für “Datei ohne Befund”, Rot signalisiert eine Warnung, wobei die Verdachtsstelle inmitten der Zeile gelb hervorgehoben wird.

Ist man sich sicher, dass eine Zeile definitiv keine Gefahr darstellt, kann sie per Klick auf “Nicht erneut hinweisen” stumm geschaltet werden. Bei nächster (automatischer oder manueller) Prüfung wird diese Stelle im Code übersprungen.

![Manuelle Prüfung der WordPress-Templates](https://github.com/pluginkollektiv/assets/blob/master/antivirus/images/antivirus-manueller-check.png)
_Manuelle Prüfung der WordPress-Templates_


###Google Safe Browsing###
Seit Version 1.3.4 verfügt das Plugin über eine wertvolle Möglichkeit, auf den Datenbestand von [Google Safe Browsing](http://en.wikipedia.org/wiki/Google_Safe_Browsing) zurückgreifen zu können. Sobald Google der Meinung ist, die Website wurde von einem Infekt befallen und stellt eine Gefahr dar, bekommt das AntiVirus-Plugin es mit und benachrichtigt den Blog-Administrator per E-Mail. Die E-Mail beinhaltet einen Link zur Google Safe Browsing Diagnoseseite mit weiterführenden Informationen.

###Hilfreiche Links für gehackte Websites:###

* [FAQ - My site was hacked](http://codex.wordpress.org/FAQ_My_site_was_hacked)
* [Über Malware und gehackte Websites](http://support.google.com/webmasters/bin/answer.py?hl=de&answer=163633&topic=2365140&ctx=topic)
* [Webmasters help for hacked sites](http://www.google.com/webmasters/hacked/)

###Technische Details###
Das AntiVirus-Plugin durchsucht aktive Templates nach Blöcken, die auf einen via Code-Injektion initialisierten Virus hindeuten können. In der Regel sind es Befehle für die Kodierung, Auswertung und Ausführung von Zeichenketten als PHP-Code. Auch Werte aus den Optionsfeldern der Datenbank werden herangezogen und analysiert.

***

# Sprungmarken
* [[Funktionen|de Funktionen]]
* [[Funktionsweise|de Funktionsweise]]
* [[Download|de Download]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]
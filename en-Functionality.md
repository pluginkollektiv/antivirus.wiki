Language: [[en|en Functionality]], [[de|de Funktionsweise]]

Injections, exploits, viruses, malware, hacks - a common denominator: Sneaky infiltrated code. And this code has only one job: to be executed!

By using sophisticated techniques, every imaginable possibility is used to make the implanted code, the executed activity and the results unrecognizable - the trickbox of the attackers are groundless and manifold. As a blogger, it is extraordinarily difficult: If you are unintentionally a victim of an attack, you do not always recognize the serious infection and the nasty exploitation of the blog promptly.

Kaum ein Blogbetreiber inspiziert den Quelltext seiner Seiten in regelmäßigen Zeitabschnitten, um eventuell automatisch eingefügte, aber nicht selten ausgeblendete Links zu Erotik- und Casino-Seiten zu lokalisieren. Auch die Templates auf dem FTP-Server werden kaum bis nie einer optischen Kontrolle unterzogen – ist eine Datei vom Virus befallen, würde die Modifizierung durch Dritte erst eine Zeit später auffallen, wenn überhaupt.

In summary: injected pest hide themselves and their work. As a result, they act undetected and undisturbed over a longer period of time. Thereby causing enormous damage.

###Early warning system for WordPress###
Nun gut, die Tragödie ist geschildert und verstanden: Der Schaden wäre enorm, wenn nicht sofort nach dem Eingriff bzw. Angriff reagiert wird. Doch wie aktiv werden, wenn man als Blogbetreiber von der getätigten Infektion nichts mitkriegt – schließlich kündigt sich die Aktion nicht an? Genau bei diesem Problem leistet das erste AntiViren-Plugin für WordPress eine grandiose und unerlässliche Hilfe: [AntiVirus für WordPress](http://wpantivirus.de/) prüft relevante Template-Dateien auf möglicherweise injizierten Code. Wahlweise manuell oder automatisch im Hintergrund.

Nach dem Aktivieren des AntiVirus für WordPress lässt sich die Funktionalität des Plugins in Anspruch nehmen. Die unter Einstellungen verfügbare Checkbox schaltet automatische Kontrollabläufe scharf: Einmal täglich werden Templates des verwendeten WordPress-Theme auf bösartige Abschnitte gescannt, bei Verdacht bekommt der Administrator des Blogs eine Benachrichtigung per E-Mail zugeschickt. Alternativ kann eine beliebige E-Mail-Adresse hinterlassen werden.

![Automatic check in AntiVirus for WordPress](https://github.com/pluginkollektiv/assets/blob/master/antivirus/images/antivirus-automatischer-check.png)
_Automatic check in AntiVirus for WordPress_

###Manual check###
Die händisch angestoßene Untersuchung liest alle Theme-Dateien sofort ein und wertet den Inhalt gleichzeitig aus. Das Ergebnis ist eine Liste an Dateien, die dem Check unterzogen worden sind. Bei der Ausgabe spielen Farben eine bedeutende, jedoch selbsterklärende Rolle: Grün steht für “Datei ohne Befund”, Rot signalisiert eine Warnung, wobei die Verdachtsstelle inmitten der Zeile gelb hervorgehoben wird.

Ist man sich sicher, dass eine Zeile definitiv keine Gefahr darstellt, kann sie per Klick auf “Kein Virus” stumm geschaltet werden. Bei nächster (automatischer oder manueller) Prüfung wird diese Stelle im Code übersprungen.

![Manual check of WordPress templates](https://github.com/pluginkollektiv/assets/blob/master/antivirus/images/antivirus-manueller-check.png)
_Manual check of WordPress templates_


###Google Safe Browsing###
Since version 1.3.4, the plugin has a valuable opportunity to access the data of [Google Safe Browsing](http://en.wikipedia.org/wiki/Google_Safe_Browsing). Once Google thinks the website has been infected and is a threat, the AntiVirus plugin will notice it and notify the blog administrator by e-mail. The email contains a link to the Google Safe Browsing Diagnostics page with more information.

###Helpful links for hacked websites:###

* [FAQ - My site was hacked](http://codex.wordpress.org/FAQ_My_site_was_hacked)
* [About Malware and hacked Websites](http://support.google.com/webmasters/bin/answer.py?hl=en&answer=163633&topic=2365140&ctx=topic)
* [Webmasters help for hacked sites](http://www.google.com/webmasters/hacked/)

###Technical details###
The AntiVirus plugin searches active templates for blocks that can indicate a virus initiated via code injection. Typically, there are commands for encoding, evaluating and executing string as a PHP code. Values from the option fields of the database are also used and will be analyzed.

***

# Jumping marks
* [[Features|en Features]]
* [[Functionality|en Functionality]]
* [[Download|en Download]]
* [[Changelog|en Changelog]]
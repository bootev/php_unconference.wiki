# PhpUnconf 2015 Vortraege Samstag

## In tree I believe & Java Content Repository in PHP
Speaker: [Ekkehard Dörre](https://www.xing.com/profile/Ekkehard_Doerre), [Till Kubelke](https://www.xing.com/profile/Till_Kubelke2), [Soenke Ruempler](https://www.xing.com/profile/Soenke_Ruempler)

Zunächst hat uns Ekke kurz in Anwendungsfälle von Baumstrukturen eingeführt und warum wir uns darum gut und intuitiv bewegen können. Danach hat Till einen Überblick in die Implementierung des Java Content Repository in PHP (PHPCR) gegeben. JVC bietet eine Basis für die Ablage der Daten, die eigentlich jedes CMS benötigt. Sönke hat uns von konkreten Anwendungen von JVC ähnlicher Ablagestruktur in Rahmen von Jimdo gegeben. Große bekannte Player, die darauf aufbauen sind z.B. [Sulu](http://sulu.io/en) und [Neos](https://www.neos.io/).

## Get rid of crontabs
Speaker: Marc Siebeneicher

* History lesson
  * php cronjobs as http requests
* The choice of an executor
  * Chronos, Job-Runner, jobby, Celery, Rundeck, Jenkins
* Mesos with Chronos
  * Keyfacts: scalling, feature set, pro and cons
* The php side
  * What we want ...
  * What the executor want ...
  * How trivago reached that target
  * The monitoring
* How to manage >200 cronjobs from >100 developer
  * manage cron jobs like a git repository ([chapi](https://github.com/msiebeneicher/chapi))

Slides: [slideshare](http://www.slideshare.net/secret/4OcIaSKWMupFAq)

## Architecture/Distributed Systems

## Dependency Management

## PHPSpec a SpecBDD tool
Speaker: Erik
* Unterschiede zwischen PHPUnit und PHPSpec wurden beleuchtet. Auch wenn beide Tools einen überschneidenen Funktionsumfang gibt, gibt es gute Gründe *beide* einzusetzen. Ein wichtiger Unterschied ist die Sichtweise: PHPUnit schaut eher auf die Funktion einer Klasse, während PHPSpec das Verhalten betrachtet.
* PHPSpec lässt viele Lösungswege absichtlich nicht zu, um den Entwickler zu besserem Codestyle anzuhalten. "Wenn es in PHPSpec nicht geht, dann hat es seinen Grund. Vielleicht solltest Du es auf diese Weise nicht tun?"
* Magic Funktions von PHPSpec erschweren die Autocompletion
* Mocking ist mit Prophecy direkt in PHPSpec integriert. Mocks sind immer vollständig (keine teilweises Mocking möglich). Alles muss/soll gemockt werden. Keine Tests auf ungemockten Kollaborateuren.
* Vorstellung von Promises und Expectations anhand von Beispielen.
* Tipp: Benutze @mixin zur Vervollständigung in deiner IDE und lege es in dein specification template
* Tipp: Beachte den Übergang und Bedarf von Integrationstests 

## Scrum Anwendungsfehler - ein Erfahrungsbericht
Speaker: [Tobias Ranft](https://www.xing.com/profile/Tobias_Ranft) 

[Slides](http://de.slideshare.net/Tobinium/scrum-anwendungsfehler)

Tobias: [Hier](http://blog.crisp.se/2013/06/10/mattiasskarin/introducing-concepts) der versprochene Nachtrag einer Methode, die versucht, den Kern einer Idee bis zur Implementierung zu bewahren. [Concepts von Mattias Skarin](http://blog.crisp.se/2013/06/10/mattiasskarin/introducing-concepts) [Video](https://www.youtube.com/watch?v=88zPNkvhZa4)

## TDD - Hands On

Speaker: [Marcelo Jacobus](https://github.com/mjacobus)

We worked together in building a simple database in PHP. The produced code is [here](https://github.com/mjacobus/SimpleDb/tree/phpunconference), and it is buggy!
Why don't you give a try exposing the bug in a unit test, fix it and create a pull request? 

The presentation video is [here](https://www.youtube.com/watch?v=kArYaVGkiu8)


## VIM as PHP IDE

Speaker: [Marcelo Jacobus](https://github.com/mjacobus)

VIM is a very powerful editor. You can master that to the point where you only use VIM for full time development.
Talk based on [this](http://mjacobus.github.io/2015/04/17/using-vim-as-a-php-ide.html) blog post.

The presentation video is available [here](https://www.youtube.com/watch?v=2ME-aqoUpaU)

You can get the speakers VIM configuration [here](https://github.com/mjacobus/.dotfiles);


## Get to know CouchDB

Speaker: [Julius Beckmann](https://github.com/h4cc)

Slides: [https://github.com/h4cc/get-to-know-couchdb-presentation](https://github.com/h4cc/get-to-know-couchdb-presentation)

CouchDB ist eine eher unbekannte und häufig unterschätze NoSQL Datenbank mit restfull HTTP API, die man trotzdem auf dem Schirm haben sollte wenn "Availability" und "Partition Tolerance" oder Replikation gefordert sind.

## Interoperable PHP

Speaker: [Anatol Belski](https://github.com/weltling)

Slides: [http://www.slideshare.net/weltling/interoperable-php](http://www.slideshare.net/weltling/interoperable-php)

The talk focuses on the PHP cross-platform compatibility. There are pure PHP details, as well as internal implementation details and explanations of some platform features. The goal is to give PHP developers a better sight into some low level happenings, which helps to handle awkward situations and to improve the PHP code.

## DevOpsSecurity, Automatisierung von Sicherheitsprüfungen

Speaker: [Timo Pagel](https://www.xing.com/profile/Timo_Pagel)

[Slides](
https://docs.google.com/presentation/d/1pUvTFZYCamO6AaJbK4GzgAMZNLdZohu5ZV8jOpGjSL4/edit?usp=sharing)

## Technische Schulden abbauen

Speaker: [Carola Lilienthal](https://twitter.com/cairolali)

Slides: [Technische_Schulden_Abbauen.pdf](http://www.wps.de/fileadmin/user_upload/download/Aktuell_PDF/Technische_Schulden_abbauen.pdf)

Die wenigsten Entwicklungsteams haben heute noch die Chance, ein komplett neues System from scratch zu entwickeln. Meistens stehen wir vor der Herausforderung, ein bestehendes über Jahre gewachsenes System zu warten und auszubauen. Damit das auf Dauer gelingen kann, brauchen wir eine qualitativ hochwertige und flexible Architektur mit möglichst wenig technischen Schulden. Sind die technischen Schulden gering, dann finden sich die Wartungsentwickler gut im System zurecht. Sie können schnell und einfach Bugs fixen und haben keine Probleme kostengünstig Erweiterungen zu machen. Wie kommen wir in dieses gelobte Land der Architekturen mit reduzierten Schulden?
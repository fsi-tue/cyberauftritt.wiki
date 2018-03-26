Um zu gewährleisten, dass alle Links funktionieren, nutzen wir einen [HTML Proofer](https://rubygems.org/gems/html-proofer). Dieser überprüft, ob alle Links noch funktionieren und informiert über tote Links, sofern es welche gibt.

#### Lokales testen

`html-proofer` sollte bereits über das Projekt `Gemfile` installiert worden sein. Falls dies nicht der Fall sein sollte, wiederhole am besten nochmal die Schritte in der [Installations Anleitung](/fsi-tue/fsi-tue.github.io/wiki/Installation).

Sollte alles korrekt installiert sein, kannst du deine Änderungen lokal testen, in dem du folgende Befehle in der Konsole ausführst:

```
bundle exec jekyll build
bundle exec htmlproofer ./_site
```

#### Continous Integration

Um zu kontinuierlich zu überprüfen, dass alle Verlinkungen zumindest existieren, nutzten wir [Travis](https://travis-ci.org/). Travis ist ein Online Dienst, der die oben genannten Befehle nach jedem push und für jeden Pull Request durchführt. Dies gibt uns die Sicherheit, dass Änderungen nichts kaputt machen. Die aktuelle Konfiguration findest du
[hier](https://github.com/fsi-tue/fsi-tue.github.io/blob/master/.travis.yml) und eine Übersicht der letzten Builds [hier](https://travis-ci.org/fsi-tue/fsi-tue.github.io/).

Falls du das Repository geforkt hast, macht es unter Umständen Sinn, Travis auch für dein Repository zu aktivieren. 

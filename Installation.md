Um diese Seite nutzen zu können, musst du [ruby](https://www.ruby-lang.org/de/) und [jekyll](https://jekyllrb.com/) installiert haben.

Nachdem du erfolgreich `ruby` installiert hast, kannst du `jekyll` mittels [ruby's gems](https://rubygems.org/) installieren:

```
# Install Jekyll and Bundler gems through RubyGems
gem install jekyll bundler
```

Danach kannst du das Repository clonen und die notwendingen Abhängigkeiten installieren

```
git clone https://github.com/fsi-tue/fsi-tue.github.io.git
cd fsi-tue.github.io
bundle install
```

Danach kannst du eine lokale Version starten:

```
bundle exec jekyll serve
```

Danach sollte dir eine lokale Version unter http://127.0.0.1:4000/ zur Verfügung stehen.

Alle lokalen Änderungen (außer an `_config.yml`) sollten dann sofort aktiv werden

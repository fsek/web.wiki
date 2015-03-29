Welcome to the web wiki!

## Server setup
Vi kör två servrar:
* dev: `/home/deploy/dev/current`
* master: `/home/deploy/production/current`

Båda körs via nginx/passenger som `deploy`. Config filen ligger under `/opt/nginx/conf/nginx.conf` Gems är installerade under `vendor/cache` för varje server. Vi använder rbenv för att kunna köra olika rails-versioner på servrarna. Vilken version som körs kan ändras i `.ruby-version` som ligger lokalt (se till att den nya versionen är installerad före!).


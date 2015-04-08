Welcome to the web wiki!

## Server setup
Vi kör två servrar:
* dev: `/home/deploy/dev/current`, DB: `db/fsek_dev`
* master: `/home/deploy/production/current`, DB: `db/fsek_production`

Ev. config ligger under `/home/deploy/production/shared` och symlinkas in under deploy fasen. Vi använder Samson för att deploya, den hittar ni på [http://samson.fsektionen.se](samson.fsektionen.se).

Båda körs via nginx/passenger som `deploy`. Config filen ligger under `/opt/nginx/conf/nginx.conf` Gems är installerade under `vendor/cache` för varje server. Vi använder rbenv för att kunna köra olika rails-versioner på servrarna. Vilken version som körs kan ändras i `.ruby-version` som ligger lokalt (se till att den nya versionen är installerad före!).

## Rails console
Logga in som deploy user: `sudo su deploy`
* Production: `cd /home/deploy/dev/current && rbenv exec bundle exec rails c development`
* Dev: `cd /home/deploy/production/current && rbenv exec bundle exec rails c production`
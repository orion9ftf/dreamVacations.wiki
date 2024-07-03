### Configuraciones básicas:

Configuración de parámetros en la nube

Change the platform

Para que el servidor pueda compilar la app, se debe estar en arquitectura 64, de linux:
```sh
$ bundle lock --add-platform x86_64-linux
$ bundle install
```

Las variables que se utilizaron fue:

Environment Variables:

```rb
SECRET_KEY_BASE=[youkey]
RACK_ENV=production
RAILS_ENV=production
RAILS_SERVE_STATIC_FILES=enabled
RAILS_LOG_TO_STDOUT=enabled
```

Hay un apartado donde te pide poner los comando que se ejecutarán en la terminal de la nube:

Comandos:

```sh
bundle install
RAILS_ENV=production bundle exec rake assets:precompile
bin/rails db:create
bin/rails db:migrate
rails server -p $PORT -e ${RAILS_ENV:-production}
```



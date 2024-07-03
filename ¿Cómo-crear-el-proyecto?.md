## Vacations Api

`rvm` presenta algunos errores al momento de instalar la versión de `ruby -v 3.2.4`

Se utilizan los siguientes comando para instalar la versión 3.2.4 de Ruby:

```shell
$ brew --prefix openssl@1.1
$ rvm get stable
$ rvm requirements
// para Mac
$ brew install -y build-essential libssl-dev libreadline-dev zlib1g-dev
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" 
$ \curl -sSL https://get.rvm.io | bash -s stable\nsource ~/.rvm/scripts/rvm
$ brew install autoconf automake libtool pkg-config openssl readline libyaml gmp libksba\n
```

Cargar los datos en el archivo local:

```sh
$ cd ~/.zshrc
$ nano ~/.zshrc
```

```sh
export PATH="/opt/homebrew/bin:$PATH"
export LDFLAGS="-L/opt/homebrew/opt/openssl@1.1/lib"
export CPPFLAGS="-I/opt/homebrew/opt/openssl@1.1/include"
export PKG_CONFIG_PATH="/opt/homebrew/opt/openssl@1.1/lib/pkgconfig"
```

Instalar Ruby 3.2.4
```sh
$ rvm install 3.2.4 --with-openssl-dir=$(brew --prefix openssl@1.1)\n
```

Ver versiones instaladas:
```sh
$ rvm list
```

Cargar la -v
```sh
$ rvm reload
```

Usar la -v específica:
```sh
$ rvm use 3.2.4
$ ruby -v
```

Crear el proyecto:

```sh
$ rails _6.1.3_ new vacation-app -d postgresql
```

Proyecto:
```sh
$ cd vacation-app && code .
$ bundle install
```

Crear modelo Vacation:
```sh
$ rails g model Vacation id_employee:integer employee_name:string email:string leader:string start_date:date end_date:date type:string reason:text state:string
```

```sh
$ rails db:create
$ rails db:migrate
$ rails g controller api/v1/vacacions
```

Gemas necesarias:

```sh
$ gem install roo rack-cors kaminari ransack devise csv
$ rails s -p 3001
```

Crear proyecto en React:
```sh
$ npx create-react-app nala-test-react
$ cd nala-test-react
$ npm install axios
$ npm install @mui/material @emotion/react @emotion/styled
$ npm i react-router-dom bootstrap sweetalert2 sweetalert2-react-content @fortawesome/fontawesome-free
$ npm audit fix --force
$ npm start
```

***Asegúrate de tener ambos repositorios para correr el proyecto, considerando que esta pensado en backend***





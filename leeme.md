## Permisos:

```cmd
cd /ruta/de/tu/proyecto
sudo chown -R $USER:$USER .
chmod -R u+rwX .
```

## Herramientas

```cmd
ruby -v
rails -v
hostname
```

## Inicializar proyecto

```cmd
rails new . --database=postgresql
```

## Instalar gemas en la ubicación indicada

```cmd
bundle config set --local path '~/.gem'
bundle config set --local cache_path '~/.gem/cache'
bundle install
```

## Iniciar desarrollo

```cmd
rails db:create
rails server -b 0.0.0.0
rails routes

rails generate controller Welcome index

spring stop
rm -rf tmp/cache/bootsnap*

rails console
ActiveRecord::Base.configurations.configs_for(env_name: "development", name: "primary").configuration_hash
getent hosts db

```
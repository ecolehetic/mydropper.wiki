## Configuration

Vous avez à votre disposition un fichier de configuration dans App\Config\config.ini

```ini
[globals]

ENCODING        = utf-8
DEBUG           = 3
AUTOLOAD        = ./
SALT            = CaVcNkTV76a7h2hu732BP2

ORGANIZE_UPLOAD = true
AVATAR_SIZE     = 400

PREFIX_URI      = /PHP14/Web

ASSETS          = assets/
UI              = app/views/
LOGS            = app/logs/
CACHE		    = assets/cache/

TWIG_DEBUG      = true
TWIG_AUTORELOAD = true

DB_DRIVER       = mysql
DB_HOST         = 195.154.72.212
DB_NAME         = mydropper
DB_USER         = mydropper
DB_PASS         = hetic_myDropper_2015
DB_PORT         = 3306
DB_CHARSET      = utf8
DB_COLLATION    = utf8_unicode_ci
DB_UNIX_SOCKET  =
DB_PREFIX       =
```

**Les champs (PREFIX_URI|DB_HOST|DB_NAME|DB_USER|DB_PASS) doivent être changés pour un bon fonctionnement du site internet.**

**Ensuite le champ (SALT) doit être changé (22 caractères exactement).**
## Configuration

Vous avez à votre disposition un fichier de configuration dans App\Config\config.ini

```ini
[globals]

ENCODING                    = utf-8
DEBUG                       = 0
SALT                        = CaVcNkTV76a7h2hu732BP2
PUSHBULLET_API_KEY          =

ORGANIZE_UPLOAD             = true
AVATAR_SIZE                 = 400

PREFIX_URI                  = /

ASSETS                      = assets/
UI                          = app/Views/
LOGS                        = app/Logs/
CACHE                       = assets/cache/

TWIG_DEBUG                  = true
TWIG_AUTORELOAD             = true

DB_DRIVER                   = mysql
DB_HOST                     = 
DB_NAME                     =
DB_USER                     =
DB_PASS                     =
DB_PORT                     = 3306
DB_CHARSET                  = utf8
DB_COLLATION                = utf8_unicode_ci
DB_UNIX_SOCKET              =
DB_PREFIX                   =

MAIL_HOST                   = smtp.gmail.com
MAIL_PORT                   = 465
MAIL_SCHEME                 = ssl
MAIL_USER                   = servicesmydropper@gmail.com
MAIL_PASS                   = mydropper
```

**Les champs (PREFIX_URI|DB_HOST|DB_NAME|DB_USER|DB_PASS) doivent être changés pour un bon fonctionnement du site internet.**

**Ensuite le champ (SALT) doit être changé (22 caractères exactement).**
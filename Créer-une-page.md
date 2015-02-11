## Créer une page

Faite la route dans App\config\routes.ini
```ini
GET /home  = APP\CONTROLLERS\IndexController->index
```

Faites le controller dans App\Controllers
```php
<?php

namespace APP\CONTROLLERS;

/**
 * Class IndexController
 */
class IndexController extends BaseController
{

    function index()
    {
        $this->render(true);
    }

}
```

Si une méthode est égal à une vue pour le SEO vous pouvez ajouter le titre / description de la page dans App\Config\seo.php
```php
<?php

return [
    'index' => [ // Nom du Controller
        'index' => [ // Nom de la méthode
            'title'       => 'Home',
            'description' => 'Description de notre service.'
        ]
    ]
];
```
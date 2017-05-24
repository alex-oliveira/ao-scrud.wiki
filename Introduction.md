# Ao-Scrud

Resources for a Super CRUD with Laravel

## Installation

### 1) Install
````
$ composer require alex-oliveira/ao-scrud
````

### 2) Configure "config/app.php" file
````
'providers' => [
    /*
     * Vendor Service Providers...
     */
    AoScrud\ServiceProvider::class,
],
````

## Samples

Bellow, do you can see some fast samples, but if you need more information, do you can [**open the wiki**](https://github.com/alex-oliveira/ao-scrud/wiki).

### Controller
````
namespace My\Controllers;

use AoScrud\Controllers\ScrudController;
use My\Services\UserService;

class UsersController extends ScrudController
{
    /**
     * @param UserService $service
     */
    public function __construct(UserService $service)
    {
        $this->service = $service;
    }
}
````

### Services
````
namespace MY\Services;

use AoScrud\Services\ScrudService;
use My\Models\User;

class UserService extends ScrudService
{
    public function __construct()
    {
        parent::__construct();
    }
}
````
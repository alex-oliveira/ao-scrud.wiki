# Installation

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

# Utilization

## Controller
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
Discover more about [**controllers**](https://github.com/alex-oliveira/ao-scrud/wiki/1\)-Controllers).

## Service
````
namespace MY\Services;

use AoScrud\Services\ScrudService;
use My\Models\User;

class UserService extends ScrudService
{
    public function __construct()
    {
        parent::__construct();

        // SEARCH //----------------------------------------------------------------------------------------------------

        $this->search
            ->model(User::class)
            ->columns(['id', 'name'])
            ->otherColumns(['full_name', 'email', 'visited_at', 'created_at', 'updated_at'])
            ->setAllOrders()
            ->rules([
                'id' => '=',
                [
                    'name' => '%like%|get:search',
                    'full_name' => '%like%|get:search',
                    'email' => '%like%|get:search'
                ]
            ]);
    }
}
````
Discover more about [**services**](https://github.com/alex-oliveira/ao-scrud/wiki/2\)-Services).
É através dos controllers que os recursos de um serviço serão expostos aos utilizadores de sua API. Os controllers não são o coração do **AoScrud** (são os recursos dos serviços), mas como o pacote provoca uma forte padronização dos recursos que ele abrange, notou-se que dava pra economizar um pouquinho de tempo na criação de boa parte destes controllers, daí surgiu o **ScrudController**.

### Uso padrão

Se você deseja criar um controller para expor todos os recursos de um serviço que estende a classe **ScrudService** você só precisa fazer este controller estender ScrudController, injetar o serviço no construtor e pronto!

````
namespace My\Controllers;

use AoScrud\ScrudController;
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

### Uso alternativo

Se você não deseja expor todos os recursos padrões de um serviço que estende a classe ScrudService, ou se seu serviço implementa apenas alguns dos recursos do pacote, você pode implementar apenas os recursos desejados.

````
namespace My\Controllers;

use AoScrud\Actions\Index;
use AoScrud\Actions\Show;
use Illuminate\Routing\Controller;
use My\Services\UserService;

class UsersController extends Controller
{    
    /**
     * @var UserService
     */
    protected $service;

    use Index, Show;

    /**
     * @param UserService $service
     */
    public function __construct(UserService $service)
    {
        $this->service = $service;
    }
}
````

## Router

Se você quiser seguir o padrão, o AoScrud também lhe oferece uma forma mais rápida de escrever suas rotas. Normalmente, poderíamos ter que escrever nossas rotas assim:
````
Route::group(['prefix' => 'users', 'as' => 'users.'], function () {
    Route::get('/',             ['as' => 'index',   'uses' => 'UsersController@index']);
    Route::get('/{id}',         ['as' => 'show',    'uses' => 'UsersController@show']);
    Route::post('/',            ['as' => 'store',   'uses' => 'UsersController@store']);
    Route::put('/{id}',         ['as' => 'update',  'uses' => 'UsersController@update']);
    Route::put('/{id}/restore', ['as' => 'restore', 'uses' => 'UsersController@restore']);
    Route::delete('/{id}',      ['as' => 'destroy', 'uses' => 'UsersController@destroy']);
});
````

Mas com o AoScrud podemos escrever assim:
````
Route::group(['prefix' => 'users', 'as' => 'users.'], function () {
    AoScrud()->router('UsersController')->do();
});
````

E caso você queira usar, ou não, apenas determinado caso você ainda pode usar os métodos **only()** e  **->exept()**
````
Route::group(['prefix' => 'users', 'as' => 'users.'], function () {
    AoScrud()->router('UsersController')->only(['index', 'show'])->do();
});
````

## Considerações

Logicamente, você ainda pode adicionar seus próprios endpoints aos controllers, além de sobrescrever os herdados.
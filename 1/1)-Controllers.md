Os recursos dos serviços são o coração do **AoScrud** e sua utilização costuma provocar controller extremamente enxutos
e repetitivos. Como não gostamos de códigos repetitivos criamos o **ScrudController**, que em vários casos pode
abstrair completamente toda sua lógica de controoler e economizar muitas linhas.

## Uso padrão
Se seu controller irá expor todos os recursos de um serviço que estende a classe **ScrudService**, você só precisa
faze-lo estender a classe **ScrudController**, injetar o serviço no construtor e pronto!
````
namespace My\Controllers;

use AoScrud\Core\ScrudController;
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

## Uso alternativo
Se você não deseja expor todos os recursos padrão de um serviço que estende **ScrudService**, ou se seu serviço
implementa apenas alguns dos recursos do pacote, você pode fazer algo assim:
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

## Considerações
Logicamente, você ainda pode adicionar seus próprios endpoints aos controllers, além de sobrescrever os herdados.
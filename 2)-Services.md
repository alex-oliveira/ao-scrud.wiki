Um serviço será considerado como um grupo de "recursos", relacionados a um modelo do sistema, que poderão ser expostos por uma API ou utilizados internamente pelo próprio sistema.

## Uso padrão

Estendendo a classe **ScrudService** seu serviço herdará automaticamente os "recursos": **Search**, **Create**, **Read**, **Update**, **Destroy** e **Restore**. Após estender essa classe, é provável que a maior parte do trabalho fique a cerca de setar suas preferências para os objetos de configuração de cada recurso.

````
namespace My\Services;

use AoScrud\Services\ScrudService;
use My\Models\User;

class UserService extends ScrudService
{
    public function __construct()
    {
        parent::__construct();

        $this->search
            ->model(User::class)
            ->columns(['id', 'name'])
            ->rules([
                'id' => '=',
                [
                    'name' => '%like%|get:search',
                    'email' => '%like%|get:search'
                ]
            ]);

        $this->read->...

        $this->create->...

        $this->update->...

        $this->destroy->...

        $this->restore->...
    }
}
````

## Uso alternativo

A class **ScrudService** fornecerá todos os 6 recursos do pacote de uma só vez, mas você não é obrigado a utilizar todos e nem mesmo estender **ScrudService**. Desta forma se você deseja utilizar, por exemplo, exclusivamente o recurso **Search**, você pode fazer seu serviço implementá-lo diretamente.

````
namespace My\Services;

use AoScrud\Services\Configs\SearchConfig;
use AoScrud\Services\Resources\SearchResource;
use AoScrud\Services\Resources\SearchResourceInterface;
use My\Models\User;

class UserService implements SearchResourceInterface
{
    use SearchResource;

    public function __construct()
    {
        $this->search = app()->make(SearchConfig::class);
        $this->search
            ->model(User::class)
            ->columns(['id', 'name'])
            ->rules([
                'id' => '=',
                [
                    'name' => '%like%|get:search',
                    'email' => '%like%|get:search'
                ]
            ]);
    }
}
````

## Considerações

Logicamente, você ainda pode adicionar seus próprios recursos aos serviços, além de sobrescrever os herdados ou utilizar os diversos callbacks disponíveis nos objetos de configuração. Siga os links para saber mais sobre as configurações de 
[**search**](https://github.com/alex-oliveira/ao-scrud/wiki/2.1\)-Search), 
[**create**](https://github.com/alex-oliveira/ao-scrud/wiki/2.2\)-Create), 
[**read**](https://github.com/alex-oliveira/ao-scrud/wiki/2.3\)-Read), 
[**update**](https://github.com/alex-oliveira/ao-scrud/wiki/2.4\)-Update), 
[**destroy**](https://github.com/alex-oliveira/ao-scrud/wiki/2.5\)-Destroy), 
[**restore**](https://github.com/alex-oliveira/ao-scrud/wiki/2.6\)-Restore).
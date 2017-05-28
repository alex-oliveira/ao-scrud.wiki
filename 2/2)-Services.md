Dentro do pacote, consideramos que um serviço é um grupo de "**recursos**", relacionados a um modelo do sistema, que
poderão ser expostos por uma API ou utilizados internamente pelo próprio sistema.

## Uso padrão
Estendendo a classe **ScrudService** seu serviço herdará automaticamente os "**recursos**": **Search**, **Create**,
**Read**, **Update**, **Destroy** e **Restore**. Após estender essa classe, é provável que a maior parte do
trabalho fique a cerca de setar **configurações de parâmetro** e as **configurações de evento** nos objetos de
configuração de cada recurso.
````
namespace My\Services;

use AoScrud\Core\ScrudService;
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
A classe **ScrudService** fornecerá todos os seis recursos do pacote de uma só vez, mas você não é obrigado a utilizar
todos e nem mesmo estender **ScrudService**. Se você deseja utilizar, por exemplo, exclusivamente o recurso **Search**,
você pode fazer seu serviço implementá-lo diretamente.
````
namespace My\Services;

use AoScrud\Configs\SearchConfig;
use AoScrud\Resources\SearchResource;
use AoScrud\Resources\Interfaces\ISearchResource;
use My\Models\User;

class UserService implements ISearchResource
{
    use SearchResource;

    public function __construct()
    {
        $this->search = new SearchConfig();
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
Logicamente, você ainda pode adicionar seus próprios recursos aos serviços, além de sobrescrever os herdados ou
utilizar as diversas configurações de parâmetro e evento disponíveis nos objetos de configuração. Para saber mais sobre
os recursos e suas configurações [**click aqui**](https://github.com/alex-oliveira/ao-scrud/wiki/3\)-Resources).
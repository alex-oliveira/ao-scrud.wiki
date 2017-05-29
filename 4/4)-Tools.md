Aqui você encontrará algumas ferramentas utilizadas pelo AoScrud e que também pode ser útil para suas próprias implementações.





# AoScrud()->params()





# AoScrud()->router()
Se você quiser seguir o padrão, o **AoScrud** também lhe oferece uma forma mais
rápida de escrever suas rotas. Normalmente, poderíamos ter que escrever
nossas rotas assim:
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

Mas com o **AoScrud** podemos escrever assim:
````
AoScrud()->config(['prefix' => 'users', 'as' => 'users.'])->router('UsersController')->make();
````

Ou assim, caso você quaira adicionar mais rotas ao grupo: 
````
Route::group(['prefix' => 'users', 'as' => 'users.'], function () {
    AoScrud()->router('UsersController')->make();
});
````

Caso você **não tenha** ou simplesmente **não queira** disponibilizar todos
os seis recursos padrão, você pode usar os métodos **only()** e  **exept()**.

### Only

O **only()** determina apenas quais recursos **você quer** disponibilizar,
través de um array de strings.
````
AoScrud()->router('UsersController')->only(['index', 'show'])->make();
````

### Exept
Já o **exept()** determina apenas quais **você não quer** disponibilizar.
````
AoScrud()->router('UsersController')->exept(['index', 'show'])->make();
````

### Observações
* O **only()** prevalecerá sob o **exept()** caso você tente usar os dois ao mesmo tempo.
* As strings válidas para a configuração são:
    * **index**: disponibiliza o recurso **search** na url **'/'** para requisições **GET**
    * **show**: disponibiliza o recurso **read** na url **'/{id}'** para requisições **GET**
    * **store**: disponibiliza o recurso **create** na url **'/{id}'** para requisições **POST**
    * **update**: disponibiliza o recurso **update** na url **'/'** para requisições **PUT**
    * **restore**: disponibiliza o recurso **restore** na url **'/{id}/restore'** para requisições **PUT**
    * **destroy**: disponibiliza o recurso **destroy** na url **'/{id}'** para requisições **DELETE**




# AoScrud()->transaction()
````
$t = AoScrud()->transaction()->begin();
try {
    
    // WRITE HERE YOUR CODE //
    
} catch (\Exception $e) {
    AoScrud()->transaction()->rollback($t);
    throw $e;
}
Transaction()->commit($t);
````

Follow the sample and you not will have problems with nested transactions.
````
class A
{
    public function create($data)
    {
        $t = AoScrud()->transaction()->begin();
        try {
            $this->validate($data)
            $this->save($data)
        } catch (\Exception $e) {
            AoScrud()->transaction()->rollback($t);
            throw $e;
        }
        AoScrud()->transaction()->commit($t);
    }
}

class B
{
    public function create($data)
    {
        $a = new A();
        $t = AoScrud()->transaction()->begin();
        try {
            $a->create($data);
            $this->validate($data)
            $this->save($data)
        } catch (\Exception $e) {
            AoScrud()->transaction()->rollback($t);
            throw $e;
        }
        AoScrud()->transaction()->commit($t);
    }
}
````





# AoScrud()->validate()
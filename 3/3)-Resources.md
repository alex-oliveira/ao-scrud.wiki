# Configurações

O **AoScrud** implementa seis recursos: **Search**, **Read**, **Create**, **Update**, **Destroy** e **Restore**. Cada
recurso tem sua própria classe de configuração: **SearchConfig**, **ReadConfig**, **CreateConfig**, **UpdateConfig**,
**DestroyConfig** e **RestoreConfig**, respectivamente. Cada uma dessas classes permitem diversas configurações que
determinarão os comportamentos dos recursos.

Há dois tipos de configuração: **configuração de parâmetro** e **configuração de evento**. As configurações de parâmetro
determinam como o recurso irá funcionar. Já as configurações de evento são utilizadas para extender o processo caso os
eventos sejam disparados.

### Configurações Básicas
Toda classe de configuração estende **BaseConfig** e por isso automaticamente herda implementações padrão de configuração
de parâmetro (**Model**, **Data**) e evento (**OnPrepare**, **OnPrepareEnd**, **OnPrepareError**, **OnExecute**,
**OnExecuteEnd**, **OnExecuteError**, **OnSuccess** e **OnError**).

### Configurações Específicas
Além das configurações herdadas, cada classe de configuração também permite suas próprias configurações:
* SearchConfig: **Keys**, **Columns**, **OtherColumns**, **Rules**, **Orders**, **Criteria**, **With**, **Total** e **Limit**.
* ReadConfig: **Keys**, **Columns**, **OtherColumns**, **Select**, **Obj**, **Criteria**, **With**.
* CreateConfig: **Columns** e **Rules**.
* UpdateConfig: **Keys**, **Columns**, **Rules**, **Select** e **Obj**.
* DestroyConfig: **Keys**, **Select**, **Obj**, **Block**, **Cascade**, **Dissociate**, **Soft** e **Type**.
* RestoreConfig: **Keys**, **Select** e **Obj**.

O fato de duas classes de configuração permitirem configurações com o mesmo nome, **nem sempre** significa que elas
se comportarão da mesma forma. Por exemplo, **SearchConfig** e **CreateConfig** permitem a configuração de **Rules**,
mas, neste caso, a estrutura do parâmetro esperado para a configuração é completamente diferente entre eles.





# Comportamentos Compartilhados
A grande maioria das **configurações de parâmetro** compartilham alguns comportamentos. Por exemplo, se você chamar o
método principal de uma **configurações de parâmetro** sem passar parâmetros, você obterá a configuração atual.
````
$this->search->columns(); // retorna a atual configuração para colunas padrão.
````

Já se algum parâmetro for passado, o método tentará setá-lo como a nova configuração.
````
$this->search->columns(['id', 'name']); // configura 'id' e 'name' como colunas padrão.
````

A maioria as **configurações de parâmetro** utilizam um **array estruturado** de forma pré-determinada, mas também
existem casos em que uma simples string ou um valor numérico é esperado.
````
$this->search->limit(10); // determina que apenas 10 itens devem ser retornados.
````

Todas as **configurações de parâmetro** também permitem que o parâmetro seja uma **Closure**, que será resolvida em
tempo de execução e deverá retornar um valor do mesmo tipo esperado em uma utilização normal da configuração. Quando
processada uma Closure sempre receberá como primeiro parâmetro o próprio objeto de configuração. 
````
$this->search->columns(function($config){
    $columns = ['id', 'name', 'email'];

    if(auth()->user()->admin) // verifica se o usuáruio autenticado é administrador.
        $columns[] = 'cpf'; // se for, adiciona cpf como um dos campos padrão.

    return $columns;
});
````

As **configurações de evento** possuem nomes prefixados pelo termo "**on**" e só recebem como parâmetro uma **Closure**,
que somente será executada se o evento for disparado. As Closures executadas sempre receberão como primeiro parâmetro
o próprio objeto de configuração, já o segundo parâmetro pode variar, ou nem existir, dependendo do tipo de evento.
````
$config->onExecute(function ($config) {
    // a execução do recurso foi iniciada.
});
````





# Configurações de Parâmetro
Existem apenas duas **configurações de parâmetro** comuns a todas as classes de configuração: **Model** e **Data**;

## Model

## Data






# Configurações de Evento
Existem oito **configurações de evento** possíveis para todos os recursos e na grande maioria dos casos eles terão
praticamente o mesmo funcionamento.   

### OnPrepare
É disparado quando a preparão é iniciada e sua Closure receberá como parâmetro, apenas o próprio objeto de configuração.
````
$config->onPrepare(function ($config) {
    ...
});
````

### OnPrepareEnd
É disparado quando a preparação termina sem erros. Sua Closure também receberá apenas o objeto de configuração.
````
$config->onPrepareEnd(function ($config) {
    ...
})
````

### OnPrepareError
É disparado quando algum erro acontece durante a preparação. Neste caso a exceção será o segundo parâmetro.
````
$config->onPrepareError(function ($config, $exception) {
    ...
})
````

### OnExecute
Após uma preparação bem sucedida a execução será iniciada e este evendo será disparado.
````
$config->onExecute(function ($config) {
    ...
})
````

### OnExecuteEnd
Se a execução for bem sucedida este evento será disparado. O segundo parâmetro será o resultado a ser retornado pelo recurso.
````
$config->onExecuteEnd(function ($config, $result) {
    ...
});
````

### OnExecuteError
É disparado quando algum erro acontece durante a execução. O segundo parâmetro será a própria exceção. 
````
$config->onExecuteError(function ($config, $exception) {
    ...
});
````

### OnSuccess
Disparado quando tudo é processado sem erros. O segundo parâmetro é o sultado que será retornado pelo recurso em seguida. 
````
$config->onSuccess(function ($config, $result) {
    ...
});
````

### OnError
É disparado quando qualquer erro acontece, desde que o erro não tenha sido capturado pelos eventos de erro anteriores.
````
$config->onError(function ($config, $exception) {
    ...
});
````
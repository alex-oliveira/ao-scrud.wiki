Aqui você encontrará algumas ferramentas utilizadas pelo AoScrud e que também pode ser útil para suas próprias implementações.

## AoScrud()->params()

## AoScrud()->transaction()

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

## AoScrud()->validate()

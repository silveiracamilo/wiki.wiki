### Generate app key
<pre>
$router->get('/generate_app_key', function () use ($router) {
    return bin2hex(random_bytes(16));
});
</pre>


### Redirect
<pre>
forceRedirect('/produto-desinfetante-feira-hospitalar');
forceRedirect('/produto-desinfetante-feira-hospitalar/');

function forceRedirect($from, $to='/'){
    $uri = empty($_SERVER['REQUEST_URI']) ? '' : $_SERVER['REQUEST_URI'];
    $path_info = empty($_SERVER['PATH_INFO']) ? '' : $_SERVER['PATH_INFO'];
    if($uri==$from || $path_info==$from){
        header("Location:$to");
        exit();
    }
}
</pre>

### Formatando data
date('d/m/Y', strtotime('2021-06-27'))
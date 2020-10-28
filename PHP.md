### Generate app key
<pre>
$router->get('/generate_app_key', function () use ($router) {
    return bin2hex(random_bytes(16));
});
</pre>
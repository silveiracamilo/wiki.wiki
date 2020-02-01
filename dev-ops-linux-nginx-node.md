https://docs.aws.amazon.com/pt_br/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

https://medium.com/@nishankjaintdk/setting-up-a-node-js-app-on-a-linux-ami-on-an-aws-ec2-instance-with-nginx-59cbc1bcc68c


    $:npm install express

    //code

    var express = require('express');
    var app = express();

    app.get('/', function (req, res) {
    res.send('Hello World!');
    });

    app.listen(3000, function () {
    console.log('Example app listening on port 3000!');
    });
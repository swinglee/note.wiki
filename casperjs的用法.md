```
var casper = require('casper').create(
    {
        pageSettings: {
            loadImages:true,
            loadPlugins:false,
            userAgent: 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/30.0.1599.101 Safari/537.36'
        },
        logLevel: 'info',
        verbose: true,
        stepTimeout: 20000,
        timeOut: 100000,
        onError: function(msg, backtrace) {
            this.echo("出现错误信息:" + msg + "\n" + backtrace);
        },
        onAlert: function(msg) {
            this.echo("Alert:\n" + msg);
        },
        onStepTimeout: function(timeout, stepNum) {
            this.echo('第' + stepNum + '步超时，超时时间：' + timeout + '毫秒');
            this.die();
        },
        onTimeout: function(timeout) {
            this.echo('脚本执行超时，超时时间为' + timeout + '毫秒');
            this.die();
        },
        onWaitTime: function(timeout) {
            this.echo('脚本等待超时，超时时间为' + timeout + '毫秒');
            this.die();
        }
    }
);

/*var fs = require('fs');

if(casper.cli.has(0)){
    var id = casper.cli.get(0);
    fs.write('D:\\spider\\project\\test\\txt\\log.txt', id);
}*/

//casper.userAgent();
phantom.outputEncoding = 'GBK';

//启动
casper.start();

casper.then(function() {
    this.page.customHeaders = {
        "Referer" : "http://www.boqii.com/"
    };
    this.echo("启动程序....");
});

var len = 0;//定义总步数
var verifyCode = '';//定义验证码

casper.thenOpen('http://www.boqii.com/user/login', function(){
    len = this.steps.length; //获取总步数
    this.capture('D:/spider/project/test/image/1.png');
});

//查看截图，手工打码
casper.then(function() {
    var currentLen = this.steps.length;
    if (len < currentLen) {
        for (var i = 0; i < currentLen - len; i++) {
            this.steps.pop();
        }
    }
    //this.steps.map(function(step){
        //require('utils').dump();
    //});
    this.echo("请输入验证码：");
    var system = require("system");
    verifyCode = system.stdin.readLine();
});


//输入登录信息
casper.then(function () {
    if (!this.exists('#login_form')) {
        this.echo('找不到登录表单');
        this.exit();
    }

    /*this.fill("form[id='login_form']", {
        "username": "138160646**",
        "password": "********",
        "seccodeverify": verifyCode
    }, false);*/
    this.sendKeys('form#login_form input#username', '138160646**');
    this.sendKeys('form#login_form input#password', '********');
    this.sendKeys('form#login_form input#m_verify', verifyCode, {keepFocus: false});

    this.capture('D:/spider/project/test/image/2.png');
    var mouse = require("mouse").create(this);
    this.mouse.move(300,400);
    this.echo("等待点击登录按钮");
});

//点击登录按钮
casper.then(function () {
    if (this.exists('#a_login')) {
        this.click("#a_login");
    } else {
        this.echo('找不到登录按钮');
        this.exit();
    }
    this.capture("D:/spider/project/test/image/3.png");
    this.echo("已经点击登录按钮, 跳转等待.....");
    this.wait(10000, function () {
        this.echo(this.getTitle());
        if (this.getCurrentUrl() == 'http://www.boqii.com/user/login') {
            this.echo("登录失败");
            this.capture("D:/spider/project/test/image/4-0.png");
            this.step = 3;
        } else {
            this.capture("D:/spider/project/test/image/4-1.png");
            this.echo("登录成功");
        }
    });
});

casper.run();

```
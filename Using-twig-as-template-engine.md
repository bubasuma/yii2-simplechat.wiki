Since `yii2-simplechat` lets you choose the template engine you prefer, it does not include `twig` as required dependency. So if you really want to use `twig` as the template engine, you should include manually twig packages in your project's `composer.json`.
```json
{
    "require": {
        "yiisoft/yii2-twig": "dev-master",
        "bower-asset/twig.js" : "0.8.4@stable"
    },
}
```
And make sure you have the `dev-master` version or any version > 2.0.4 of [yii2-twig](https://github.com/yiisoft/yii2-twig) installed. Because of this [issue](https://github.com/yiisoft/yii2-twig/issues/40), The demo version won't work correctly with `yii2-twig` version <= 2.0.4
Apache installation and its leveraging use next configuration section:
```
    'apache' => [
        'formula' => 'httpd',
        'vhosts' => '/Users/username/.sage/apache-vhosts',
        'config' => '/Users/username/.sage/httpd.conf',
        'brew_config_path' => '/usr/local/etc/httpd/httpd.conf',
        'brew_config_dir_path' => '/usr/local/etc/httpd',
        'localhost_path' => '/Users/username/xSage/localhost',
        'php_module' => 'LoadModule php{high_version}_module /usr/local/opt/php@{version}/lib/httpd/modules/libphp{high_version}.so',
        'php_module_header' => '#Load PHP Module'
    ]
```

### Installation
Installation can be triggered by `sage apache:install` command or as a step in `sage env:install` command.

Apache installation consists from two steps:
- install Brew formula `httpd` (see config settings `['apache']['formula']`)
- adds `Include /Users/username/.sage/httpd.conf` line at the end of `/usr/local/etc/httpd/httpd.conf` file. This's the only change which is done in apache configs.

Since the config include added at the end of apache config it can overwrite its settings. The include is generated from [template](https://github.com/ytorbyk/sage/blob/master/app/stubs/httpd.conf).
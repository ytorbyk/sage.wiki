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

Apache installation actions:
- install Brew formula `httpd` (see config settings `['apache']['formula']`)
- adds `Include /Users/username/.sage/httpd.conf` line at the end of `/usr/local/etc/httpd/httpd.conf` file. This's the only change which is done in apache configs.
- create `localhost` virtual host with `/Users/username/xSage/localhost` directory (see `['apache']['localhost_path']` config)

Since the config include added at the end of apache config it can overwrite its settings. The include is generated from [template](https://github.com/ytorbyk/sage/blob/master/app/stubs/httpd.conf).


### Uninstallation
In order to uninstall apache run `sage apache:uninstall` command or `sage env:install` command then apache will be deleted with all other sage's environment.

Apache uninstallation actions:
- uninstall Brew formula `httpd` (see config settings `['apache']['formula']`)
- delete `/Users/username/.sage/httpd.conf` config file
- delete `/usr/local/etc/httpd` directory
- delete localhost directory by `['apache']['localhost_path']` path

By default Virtual Hosts (located in `/Users/username/.sage/apache-vhosts` directory see `['apache']['vhosts']` config) are not deleted. In order to delete them pass `--force` or `-f` flag to the uninstall commands.


### Start, Stop and Restart
**Sage** uses Brew `services` in order to start|stop|restart Apache service.

Available next commands:
- `sage apache:start` alias for `sudo brew services start httpd`
- `sage apache:stop` alias for `sudo brew services stop httpd`
- `sage apache:restart` it stops services if it's running and starts it

It's possible to use Brew commands directly however be aware that Apache services should be run as root user (starts with `sudo`) 
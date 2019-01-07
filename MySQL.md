**MySQL** installation and its leveraging use next configuration section:
```php
    'mysql' => [
        'formula' => 'mysql@5.7',
        'password' => '1',
        'brew_config_path' => '/usr/local/etc/my.cnf',
        'data_dir_path' => '/usr/local/var/mysql'
    ],
    'db' => [
        'dump_path' => '/Users/username/xSage/databases'
    ],
    'progress' => [
        'formula' => 'pv'
    ]
```
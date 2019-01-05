**Sage** delivered as php phar archive. The project is built on PHP and requires v7.1.3 or higher. The phar archive is executed on system php located by path `/usr/bin/php`.

After installation there will be created two folders in your home directory:
- `~/.sage` is home folder of the application. There are stored configurations and internal scripts
- `~/xSage` is public folder and will be used in development workflows 

## Configuration
The application does not require any configuration by default, but if you want to overwrite default settings you can put them into `~/.sage/config.php` file. 

In order to get current settings run `sage env:config-dump` command, the settings will be saved in `~/xSage/config.php` file. 

Current application (v0.8.8) has next settings:
```php
<?php

return [
    'services' => [
        'dns',
        'apache',
        'mysql',
        'elasticsearch'
    ],
    'dns' => [
        'formula' => 'dnsmasq',
        'domains' => [
            'test'
        ],
        'config_path' => '/Users/username/.sage/dnsmasq.conf',
        'brew_config_path' => '/usr/local/etc/dnsmasq.conf',
        'brew_config_dir_path' => '/usr/local/etc/dnsmasq.d',
        'resolver_path' => '/etc/resolver'
    ],
    'mysql' => [
        'formula' => 'mysql@5.7',
        'password' => '1',
        'brew_config_path' => '/usr/local/etc/my.cnf',
        'data_dir_path' => '/usr/local/var/mysql'
    ],
    'progress' => [
        'formula' => 'pv'
    ],
    'db' => [
        'dump_path' => '/Users/username/xSage/databases'
    ],
    'apache' => [
        'formula' => 'httpd',
        'vhosts' => '/Users/username/.sage/apache-vhosts',
        'config' => '/Users/username/.sage/httpd.conf',
        'brew_config_path' => '/usr/local/etc/httpd/httpd.conf',
        'brew_config_dir_path' => '/usr/local/etc/httpd',
        'localhost_path' => '/Users/username/xSage/localhost',
        'php_module' => 'LoadModule php{high_version}_module /usr/local/opt/php@{version}/lib/httpd/modules/libphp{high_version}.so',
        'php_module_header' => '#Load PHP Module'
    ],
    'php' => [
        'main_version' => '7.3',
        'brew_path' => '/usr/local/bin/php',
        'brew_etc_path' => '/usr/local/etc/php',
        'brew_lib_path' => '/usr/local/lib/php',
        'brew_pear_path' => '/usr/local/share/pear',
        'taps' => [
            '7.0' => 'samgranger/php'
        ],
        'versions' => [
            '5.6',
            '7.0',
            '7.1',
            '7.2',
            '7.3'
        ],
        'mail_path' => '/Users/username/xSage/mail',
        'smtp_catcher_path' => '/Users/username/.sage/smtp_catcher.php'
    ],
    'elasticsearch' => [
        'formula' => 'elasticsearch@5.6',
        'plugins' => [
            'analysis-phonetic',
            'analysis-icu'
        ],
        'brew_config_dir_path' => '/usr/local/etc/elasticsearch',
        'data_dir_path' => '/usr/local/var/elasticsearch',
        'log_dir_path' => '/usr/local/var/log/elasticsearch/'
    ],
    'secure' => [
        'formula' => 'openssl',
        'certificates_path' => '/Users/username/.sage/certificates',
        'securable_domain' => '.test',
        'secured_domains' => [

        ]
    ],
    'completion' => [
        'formula' => 'bash-completion',
        'brew_config_completion_path' => '/usr/local/etc/bash_completion.d/sage',
        'brew_completion' => 'source $(brew --prefix)/etc/bash_completion',
        'bashrc_path' => '/Users/username/.bashrc',
        'bash_profile_path' => '/Users/username/.bash_profile'
    ],
    'software' => [
        'git',
        'composer',
        'bash'
    ],
    'm2' => [
        'configs_path' => '/Users/username/xSage/m2/configs'
    ],
    'backup_path' => '/Users/username/xSage/backups',
    'logs_path' => '/Users/username/xSage/logs',
    'tmp_path' => '/Users/username/.sage/tmp',
    'home' => '/Users/username/.sage',
    'home_public' => '/Users/username/xSage',
    'config_path' => '/Users/username/.sage/config.php',
    'filesystems' => [
        'default' => 'dump',
        'disks' => [
            'dump' => [
                'driver' => 'local',
                'root' => '/Users/username/xSage/databases',
                'disable_asserts' => true
            ],
            'm2_configs' => [
                'driver' => 'local',
                'root' => '/Users/username/xSage/m2/configs'
            ]
        ]
    ]
];
```

As you can see there are a lot of settings and paths. Almost all of them could be changed, but be careful changing them since it can cause issues.

Next settings cannot be overwritten:
```php
    'home' => '/Users/username/.sage',
    'home_public' => '/Users/username/xSage',
    'config_path' => '/Users/username/.sage/config.php',
```
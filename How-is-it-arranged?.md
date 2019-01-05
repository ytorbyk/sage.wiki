## Sage package
**Sage** delivered as php phar archive. The project is built on PHP and requires v7.1.3 or higher. The phar archive is executed on system php located by path `/usr/bin/php`. Since starting from macOS High Sierra and Mojave come with php v7.1 it should our of the box.

#### Know issue
If you are using older than macOS High Sierra OS version or you upgraded it from older version and you system php version is older than v7.1.3 you cannot execute the phar archive.

In order to check your current system php version run next command: `/usr/bin/php -v`

#### Workaround
If your system php version is older than v7.1.3 you still can use **Sage**. Do next steps:
- install php 7.1 manually via Brew: `brew install php@7.1`, skip the step if you already have it installed
- rename downloaded **sage** phar archive (if you don't have it yet, see [Installation](https://github.com/ytorbyk/sage/wiki/Installation)) on **bin-sage**
- create txt file `~/bin/sage`
- put the next text into the created file
```bash
#!/usr/bin/env bash
/usr/local/opt/php@7.1/bin/php "$HOME/bin/bin-sage" "$@"
```
- make the text file executable with command `chmod +x $HOME/bin/sage`
- Done. You can run `sage` in terminal
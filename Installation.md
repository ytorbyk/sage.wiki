1. Since Sage depends on Brew. Install or update [Homebrew](https://brew.sh/) to the latest version using brew update.
```bash
# if not installed
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# add the next line into your ~/.bash_profile file (create if not exists)

export PATH="$PATH:/usr/local/sbin:$HOME/bin:$HOME/.composer/vendor/bin"


# if installed

brew update
brew upgrade
```

2. Download phar package from [the latest release](https://github.com/ytorbyk/sage/releases/latest) and put it in `$HOME/bin/bin` folder.
```bash
# Replace <version> with the current release version
curl -L https://github.com/ytorbyk/sage/releases/download/<version>/sage.phar > $HOME/bin/sage
chmod +x $HOME/bin/sage
```

3. [Optional step] Customize configuration
```bash
# It creates configuration dump ~/xSage/config.php.
# You can customize and move it to ~/.sage/config.php before next step if you want.

sage env:config-dump
```

4. Install and configure required environments
```bash
# It's automatic, you will prompt to enter your password once and two times MySQL root password.
# If you don't have installed MySQL before, just press enter (there is no password by default).
# After installation MySQL root password is 1 (until you changed it in ~/.sage/config.php config in node mysql.password)

sage env:install
```

5. [Optional step] Install Bash completion for the application
```bash
sage env:completion
```

6. Ready to use
```bash
# Displays a list of supported commands with short descriptions

sage list
```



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
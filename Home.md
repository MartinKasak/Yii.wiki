
1) install https://windows.php.net/download#php-7.3 php ZIP file (24.39 MB), unpack 
1) intsall composer https://getcomposer.org/download/  Composer-Setup.exe. Php unpack kaust.
2) CMD, composer --version 
3) CMD käsureale composer create-project --prefer-dist yiisoft/yii2-app-basic YII
4) tööle panekuks, php yii serve
5)	php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
	php -r "if (hash_file('sha384', 'composer-setup.php') === 'a5c698ffe4b8e849a443b120cd5ba38043260d5c4023dbf93e1558871f1f07f58274fc6f4c93bcfd858c6bd0775cd8d1') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
	php composer-setup.php
	php -r "unlink('composer-setup.php');"
5) install yii extension gii
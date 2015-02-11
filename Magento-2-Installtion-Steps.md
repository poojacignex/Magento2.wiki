I have installed Magento2 with WAMP for windows and like to share the issues which I faced  during installation 

 - Need to upgrade WAMP due to Prerequisite to install Magento2
 - CURL and openssl extensions are not enable in PHP directory.

and by following below steps I will be able to install it successfully.

Prerequisite to install Magento2 :-

 1. Apache 2.2 or 2.4 
 2. PHP 5.4.x (where x = 11 or later) or 5.5.x 
 3. MySQL 5.6.x

Please following steps to install Magento2 :-

 1. Download latest magento 2 from https://github.com/magento/magento2
 2. Need to follow below steps to install composer
     - First check composer is installed or not by following commands
       - composer --help
       - composer list --help
     - If composer is installed please continue from point 3 else download composer from below link for windows
       - https://getcomposer.org/download/
     - Enable openssl in php.ini in PHP (wamp\bin\php\php5.4.12) and uncomment following line
        - ;extension=php_openssl.dll
     - Run downloaded composer exe. It wil install composer successfully.
 3. Restart your system and then open new command line to install composer in Magento 2 directory
    - Go to root directory of Magento2 and run "composer install"
    - curl extension must be enable in php.ini under php directory (wamp\bin\php\php5.4.12) and uncomment following line
      - ;extension=php_curl.dll
 4. Go to localhost/magento2/setup : It will install Magento 2 Successfully.
 5. To install sample data
    - php -f dev/tools/Magento/Tools/SampleData/install.php -- --admin_username=admin (provide admin user name provided at time of installation) 

Hopefully it will help many others to install Magento 2 smoothly.
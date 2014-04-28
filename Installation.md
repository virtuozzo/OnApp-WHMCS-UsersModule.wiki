### Prerequirements
**PHP 5.3+  
WHMCS 5+**

#####_PHP extensions:_
[Mcrypt](http://php.net/manual/en/mcrypt.installation.php)  

#####_Additional libraries:_
[OnApp PHP Wrapper](https://github.com/OnApp/OnApp-PHP-Wrapper-External)

#####_PHP settings:_
Timezone should be defined in PHP settings.  
If the timezone is not already set add the following line to your *php.ini*:

```
date.timezone = {desired timezone}
```

Line should looks like **_date.timezone = Europe/Stockholm_**  
All available timezones are listed on http://php.net/manual/en/timezones.php


### Installation
- remove/rename any previously used module's files
- copy all module's files to the root of your WHMCS directory
- copy all OnApp PHP Wrapper's files into {WHMCS}/includes/wrapper

<br><br><br><br>
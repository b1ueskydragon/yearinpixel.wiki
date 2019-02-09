until application deployed

```.sh
$ which mysql

$ /usr/local/bin/mysql -uroot -hlocalhost -Dyearinpixel_db -e "SELECT *FROM everyday_master"

$ /usr/local/bin/mysql -uroot -hlocalhost -Dyearinpixel_db -e "INSERT INTO everyday_master VALUES (1,5,CURRENT_DATE,CURRENT_TIMESTAMP)"
```


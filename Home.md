Heroku deploying:
1. Fill card data in account settings.
2. Run heroku addons:create cleardb:ignite
3. Split returned string to hash and use for database connection.
 { 'host'=>'us-cdbr-iron-east-03.cleardb.net',
   'username'=>'b929e50df4c80c',
   'password'=>'df8cef4d',
   'database'=>'heroku_e36df1354c46663'
 }
4. Import data to remote cleardb instance:
5. mysql --host=us-cdbr-iron-east-03.cleardb.net --user=b929e50df4c80c --password=df8cef4d --reconnect heroku_e36df1354c46663 < local_dump.sql
6. heroku restart

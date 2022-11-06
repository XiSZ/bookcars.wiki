Download [bookcars-demo-db.zip](https://github.com/aelassas/bookcars/releases/tag/v1.0) down to your machine.
* Restore BookCars demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="bookcars.*" --archive=bookcars.gz
```

Don't forget to set $PASSWORD.

Unzip cdn.zip on your web server so that the files will be accessible through http://localhost/cdn/bookcars/

* **Admin user:** admin@bookcars.ma
* **Password:** B00kC4r5
* **Other users Password:** B00kC4r5
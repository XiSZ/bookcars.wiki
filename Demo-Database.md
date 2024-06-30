## Windows, Linux and macOS

* Download and install [MongoDB Command Line Database Tools](https://www.mongodb.com/try/download/database-tools).
* On Windows, add MongoDB Command Line Database Tools folder to `Path` environment variable.
* Download [bookcars-db.zip](https://github.com/aelassas/bookcars/releases/latest) down to your machine, unzip it and go to the unzipped folder from a terminal.
* Restore BookCars demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="bookcars.*" --archive=bookcars.gz
```

Replace **$PASSWORD** with your MongoDB password.

If you are using MongoDB Atlas, put your MongoDB Atlas URI in `--uri=` command line argument:
```
mongorestore --verbose --drop --gzip --uri="mongodb://admin:$PASSWORD@127.0.0.1:27017/bookcars?authSource=admin&appName=bookcars" --nsInclude="bookcars.*" --nsFrom="bookcars.*" --nsTo="bookcars.*" --archive=bookcars.gz
```

Copy the content of `cdn` folder on your web server so that the files will be accessible through http://localhost/cdn/bookcars/

`cdn` folder contains the following folders:

* `users`: This folder contains users’ avatars and suppliers’ images.
* `cars`: This folder contains cars’ images.
* `temp`: This folder contains temporay files.

If you want to run BookCars from the source code or install it on Windows or Linux without using Docker, proceed as follow:

* On Windows, install IIS and copy the content of `cdn` folder in `C:\inetpub\wwwroot\cdn\bookcars`. Finally, add full access permissions to the user who is running BookCars API on `C:\inetpub\wwwroot\cdn\bookcars`.

* On Linux, install NGINX and copy content of `cdn` folder in `/var/www/cdn/bookcars`. Then, update `/etc/nginx/sites-enabled/default` as follows:
```
server {
    listen 80 default_server;
    server_name _;
    
    ...

    location /cdn {
      alias /var/www/cdn;
    }
}
```

Finally, add full access permissions to the user who is running BookCars API on `/var/www/cdn/bookcars`.

Backend credentials:
* **Username:** admin@bookcars.ma<br>
* **Password:** B00kC4r5<br>

Frontend and mobile app credentials:
* **Username:** jdoe@bookcars.ma<br>
* **Password:** B00kC4r5<br>

## Docker

To restore BookCars demo database in Docker containers, proceed as follow:

1. Make sure that the ports 80, 3001, 4002 and 27017 are not used by any application.
2. Download and install <a href="https://www.mongodb.com/try/download/database-tools">MongoDB Command Line Database Tools</a> on your local machine.
3. Add MongoDB Command Line Database Tools folder to <code>Path</code> environment variable in your local machine.
4. Download <a href="https://github.com/aelassas/bookcars/releases/latest">bookcars-db.zip</a> down to your local machine and unzip it.
5. Run the compose:<pre lang="Shell">docker compose up</pre>
6. Go to <i>bookcars-db</i> folder and restore the demo database with the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="bookcars.*" --archive=bookcars.gz
```
<!--
<pre lang="Shell">mongorestore --verbose --drop --gzip --uri="mongodb://admin:$PASSWORD@127.0.0.1:27017/bookcars?authSource=admin&appName=bookcars" --nsInclude="bookcars.*" --nsFrom="bookcars.*" --nsTo="bookcars.*" --archive=bookcars.gz</pre>
-->
Replace <code>$PASSWORD</code> with your MongoDB password set in your docker-compose.yml
7. Get API Docker container name with the following command:<pre lang="Shell">docker container ls</pre>
The name should be something like this: <code>src-api-1</code>
8. Go to <i>bookcars-db/cdn</i> folder and copy the content of the folder in API container with the following commands: <pre lang="Shell">docker cp ./cdn/users src-api-1:/var/www/cdn/bookcars
docker cp ./cdn/cars src-api-1:/var/www/cdn/bookcars</pre>
Replace <code>src-api-1</code> with your API container name.
9. Go to the backend http://localhost:3001 and login with the following credentials:<br>
<b>Username</b>: admin@bookcars.ma<br>
<b>Password</b>: B00kC4r5
10. Go to the frontend http://localhost and login with the following credentials:<br>
<b>Username</b>: jdoe@bookcars.ma<br>
<b>Password</b>: B00kC4r5

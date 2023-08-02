<p align="center">
  <img src="https://bookcars.github.io/content/docker.png" alt="" width="220" />
</p>

This section describes how to build BookCars Docker image and run it on a Docker container.

1. Clone BookCars repo:
```bash
git clone https://github.com/aelassas/bookcars.git
```
2. Set up `./api/.env.docker` by setting the following options:
```
BC_DB_PASSWORD=PASSWORD
BC_JWT_SECRET=JWT_SECRET
BC_SMTP_HOST=in-v3.mailjet.com
BC_SMTP_PORT=587
BC_SMTP_USER=USER
BC_SMTP_PASS=PASSWORD
BC_SMTP_FROM=admin@bookcars.com
BC_ADMIN_EMAIL=admin@bookcars.com
BC_BACKEND_HOST=http://localhost:3001/
BC_FRONTEND_HOST=http://localhost/
```

Replace `PASSWORD` with a strong password of your choice and `JWT_SECRET` with a secret token. Finally, set the SMTP options. SMTP options are necessary for sign up.

Replace `localhost` with an IP, a hostname or a FQDN.

If you want to enable push notifications in the mobile app, follow these [instructions](https://github.com/aelassas/bookcars/wiki/Build-Mobile-App#configuration) and set the following option:
```
BC_EXPO_ACCESS_TOKEN=EXPO_ACCESS_TOKEN
```

If you want to use HTTPS, you have to set the following options:
```
BC_HTTPS=true
BC_PRIVATE_KEY
BC_CERTIFICATE
```

3. Set up `./backend/.env.docker` by setting the following options:
```
REACT_APP_BC_API_HOST=http://localhost:4002
REACT_APP_BC_CDN_USERS=http://localhost/cdn/bookcars/users
REACT_APP_BC_CDN_TEMP_USERS=http://localhost/cdn/bookcars/temp/users
REACT_APP_BC_CDN_CARS=http://localhost/cdn/bookcars/cars
REACT_APP_BC_CDN_TEMP_CARS=http://localhost/cdn/bookcars/temp/cars
```

Replace `localhost` with an IP, a hostname or a FQDN.

If you want to change pagination mode, change `REACT_APP_BC_PAGINATION_MODE` option. You can choose between `classic` or `infinite_scroll`. This option defaults to `classic`. If you choose `classic`, you will get a classic pagination with next and previous buttons on desktop and infinite scroll on mobile. If you choose `infinite_scroll`, you will get infinite scroll on desktop and mobile.

If you want to use HTTPS, you have to update `./backend/nginx.conf`.

4. Set up `./frontend/.env.docker` by setting the following options:
```
REACT_APP_BC_API_HOST=http://localhost:4002
REACT_APP_BC_CDN_USERS=http://localhost/cdn/bookcars/users
REACT_APP_BC_CDN_CARS=http://localhost/cdn/bookcars/cars
```

Replace `localhost` with an IP, a hostname or a FQDN.

If you want to change pagination mode, change `REACT_APP_BC_PAGINATION_MODE` option.

reCAPTCHA is by default disabled on the frontend. If you want to enable it, you have to set `REACT_APP_BC_RECAPTCHA_ENABLED` to `true` and `REACT_APP_BC_RECAPTCHA_SITE_KEY` to Google reCAPTCHA site key.

If you want to use HTTPS, you have to update `./frontend/nginx.conf`.

5. Open `./docker-compose.yml` and set MongoDB password:
```yaml
version: "3.8"
services:
   api:
     build: ./api
     env_file: ./api/.env.docker
     restart: always
     ports:
       - 4002:4002
     depends_on:
       - mongo
     volumes:
       - cdn:/var/www/cdn/bookcars

   mongo:
     image: mongo:latest
     restart: always
     environment:
        # provide your credentials here
        MONGO_INITDB_ROOT_USERNAME: admin
        MONGO_INITDB_ROOT_PASSWORD: PASSWORD
     ports:
       - 27017:27017

   backend:
     build: ./backend
     depends_on:
       - api
     ports:
       - 3001:3001

   frontend:
     build: ./frontend
     depends_on:
       - api
     ports:
       - 80:3002
     volumes:
       - cdn:/var/www/cdn/bookcars

volumes:
   cdn:
```

Replace `PASSWORD` with the password that you have set in `BC_DB_PASSWORD` in `./api/.env.docker`.

6. Build and run docker image:
```bash
sudo docker compose up
```

To run the compose in background, add the `-d` option with the command:
```bash
sudo docker compose up -d
```

If you want to rebuild, use the following commands:
```bash
sudo docker compose build --no-cache
sudo docker compose up
```

If you want to check the logs of the containers for troubleshooting, use the following commands:
```
sudo docker compose logs
```

If you want to stop and remove containers, volumes, networks, and images created by `docker-compose up`, and start from a clean image, use the following commands:
```bash
sudo docker compose down --volumes
sudo docker compose build --no-cache
sudo docker compose up
```

Be careful when using the commands above. MongoDB database and cdn content will be deleted. So make sure you backup the database and cdn content before to run these commands.

That's it! BookCars backend is accessible from http://\<hostname\>:3001 and BookCars frontend is accessible from http://\<hostname\>.

If you run BookCars for the first time, you'll start from an empty database. So you have to create an admin user from the backend by filling the from http://\<hostname\>:3001/sign-up. SMTP settings must configured to process sign up. Then, secure the backend by opening `backend/src/App.js` and commenting the following line:
```
<Route exact path='/sign-up' element={<Signup />} />
```

You'll need to rebuild and run Docker image:
```bash
sudo docker compose build --no-cache
sudo docker compose up
```

Once you create the admin user, do the following:
* Go to the suppliers page and create one or multiple suppliers
* Go to the locations page and create one or multiple locations
* Go to the cars page and create one or multiple cars
* Go to the frontend, sign up, choose a car and checkout. 

Finally, you will see bookings listed in the backend dashboard.

You can use the [demo database](https://github.com/aelassas/bookcars/wiki/Demo-Database) if you want to.

Below are Docker configuration files:
* API: [Dockerfile](https://github.com/aelassas/bookcars/blob/main/api/Dockerfile)
* Backend: [Dockerfile](https://github.com/aelassas/bookcars/blob/main/backend/Dockerfile)
* Frontend: [Dockerfile](https://github.com/aelassas/bookcars/blob/main/frontend/Dockerfile)
* BookCars: [docker-compose.yml](https://github.com/aelassas/bookcars/blob/main/docker-compose.yml)

That's it. You can explore the other pages in the backend and the frontend.
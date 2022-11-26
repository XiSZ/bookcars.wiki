You need to download the [google-services.json](https://docs.expo.dev/push-notifications/using-fcm/) file and place it in *./mobile* root directory for push notifications. Otherwise, the mobile app won't start. Its path can be configured from *./mobile/app.json* configuration file through *googleServicesFile* setting option.

To run mobile app, create *./mobile/.env* file with the following options:
```
BC_API_HOST = http://localhost:4002
BC_RECAPTCHA_SITE_KEY = GOOGLE_RECAPTCHA_SITE_KEY
BC_DEFAULT_LANGUAGE = en
BC_PAGE_SIZE = 20
BC_CARS_PAGE_SIZE = 8
BC_BOOKINGS_PAGE_SIZE = 8
BC_CDN_USERS = http://localhost/cdn/bookcars/users
BC_CDN_CARS = http://localhost/cdn/bookcars/cars
BC_COMAPANY_IMAGE_WIDTH = 60
BC_COMAPANY_IMAGE_HEIGHT = 30
BC_CAR_IMAGE_WIDTH = 300
BC_CAR_IMAGE_HEIGHT = 200
BC_APP_TYPE = frontend
BC_MINIMUM_AGE = 21
```

You must configure the following options:
```
BC_API_HOST
BC_RECAPTCHA_SITE_KEY
BC_CDN_USERS
BC_CDN_CARS
```

You need to replace localhost with your IP address.

Install demo database by following these [instructions](https://github.com/aelassas/bookcars/wiki/Demo-Database).

Configure http://localhost/cdn

* On Windows, install IIS and create C:\inetpub\wwwroot\cdn\bookcars folder.
* On Linux, install Nginx and add cdn folder by changing /etc/nginx/sites-available/default as follows:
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

Configure *./api* by following these [instructions](https://github.com/aelassas/bookcars/wiki/Run-from-Code).

Run *./api* with the following command:
```
cd ./api
npm run dev
```

Run mobile app by simply downloading Expo app on your device and running the following commands from ./mobile folder:
```
cd ./mobile
npm i -g expo-cli
npm install
npm start
```

Open Expo app on your device and scan the QR code to run BookCars mobile app.
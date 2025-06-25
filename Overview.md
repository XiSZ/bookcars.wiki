In this section, you'll see the main pages of the **frontend**, the **admin panel**, and the **mobile app**.

## Frontend

From the frontend, the user can search for available cars, choose a car, and checkout.

Below is the main page of the frontend where the user can choose pickup and drop-off points and time, and search for available cars.

![Frontend Main](https://bookcars.github.io/content/screenshots/v7.5/frontend-7.5-1-tiny.png?raw=true)

Below is the search result of the main page where the user can choose a car for rental.

![Frontend Search Results](https://bookcars.github.io/content/screenshots/v7.5/frontend-7.5-2.png?raw=true)

Below is the checkout page where the user can set rental options and checkout.

If the user is not registered, they can checkout and register at the same time. They will receive a confirmation and activation email to set their password if not registered yet.

![Frontend Checkout](https://bookcars.github.io/content/screenshots/v7.5/frontend-7.5-3-3-tiny.png?raw=true)

Below is the sign-in page. On production, authentication cookies are httpOnly, signed, secure, and strict sameSite to prevent XSS, CSRF, and MITM attacks. Authentication cookies are also protected against XST attacks via a custom middleware.

![Frontend Sign In](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-4.png?raw=true)

Below is the sign-up page.

![Frontend Sign Up](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-5.png?raw=true)

Below is the page where the user can see and manage their bookings.

![Frontend Bookings](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-6.png)

Below is the page showing booking details.

![Frontend Booking Details](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-7.png)

Below is the contact page.

![Frontend Contact](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-8.png?raw=true)

Below is the car rental locations page.

![Frontend Locations](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-9.png?raw=true)

Below is the page where the customer can see and manage their notifications.

![Frontend Notifications](https://bookcars.github.io/content/screenshots/v4.2/frontend-4.2-10.png?raw=true)

There are other pages, but these are the main pages of the frontend.

---

## Admin Panel

BookCars is supplier oriented, meaning there are three types of users:

- **Admin:** Has full access to the admin panel; can do everything.
- **Supplier:** Has restricted access; can manage only their cars and bookings.
- **User:** Has access only to the frontend and mobile app; cannot access the admin panel.

BookCars supports multiple suppliers. Each supplier manages their fleet and bookings via the admin panel. It also works with a single supplier if needed.

From the admin panel, admin users can create and manage suppliers, cars, locations, users, and bookings.

When an admin creates a new supplier, the supplier automatically receives an email to create their account and access the admin panel.

Below is the admin panel sign-in page.

![Admin Panel Sign In](https://bookcars.github.io/content/screenshots/backend-1.png?raw=true)

Below is the dashboard page where admins and suppliers can see and manage bookings.

![Admin Panel Dashboard](https://bookcars.github.io/content/screenshots/v7.5/backend-7.5-1.png?raw=true)

Below is the vehicle scheduler page.

![Admin Panel Scheduler](https://bookcars.github.io/content/screenshots/v5.5/backend-scheduler.png?raw=true)

Below is the car fleet management page.

![Admin Panel Fleet](https://bookcars.github.io/content/screenshots/backend-3.png?raw=true)

Below is the page to create new cars by providing images and info.  
For car options: set `0` for free options, set a price for paid options, or leave empty to exclude.

![Admin Panel Create Car](https://bookcars.github.io/content/screenshots/backend-4.png?raw=true)

Below is the page to edit cars.

![Admin Panel Edit Car](https://bookcars.github.io/content/screenshots/backend-5.png?raw=true)

Below is the page where admins manage platform users.

![Admin Panel Manage Users](https://bookcars.github.io/content/screenshots/backend-6.png?raw=true)

Below is the booking edit page.

![Admin Panel Edit Booking](https://bookcars.github.io/content/screenshots/backend-7.png?raw=true)

There are other pages, but these are the main ones in the admin panel.

## Mobile App

From the mobile app, users can search for available cars, select a car, and checkout.

Users can also receive push notifications when their booking status updates.

<div style="display:flex; flex-wrap: wrap; gap: 10px;">

<img src="https://bookcars.github.io/content/screenshots/mobileapp-1.jpg?raw=true" alt="Mobile Main 1" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-2.jpg?raw=true" alt="Mobile Main 2" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-3.jpg?raw=true" alt="Mobile Main 3" width="200" />

</div>

Below is the search result page where the user can choose a car for rental and proceed to checkout.

<div style="display:flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">

<img src="https://bookcars.github.io/content/screenshots/mobileapp-4.jpg?raw=true" alt="Mobile Search 1" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-5.jpg?raw=true" alt="Mobile Search 2" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-6.jpg?raw=true" alt="Mobile Search 3" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-7.jpg?raw=true" alt="Mobile Search 4" width="200" />

</div>

Below are the sign in and sign up pages.

<div style="display:flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">

<img src="https://bookcars.github.io/content/screenshots/mobileapp-8.jpg?raw=true" alt="Mobile Sign In" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-9.jpg?raw=true" alt="Mobile Sign Up 1" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-10.jpg?raw=true" alt="Mobile Sign Up 2" width="200" />

</div>

Below are pages where the user can see and manage their bookings.

<div style="display:flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">

<img src="https://bookcars.github.io/content/screenshots/mobileapp-11.jpg?raw=true" alt="Mobile Bookings 1" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-12.jpg?raw=true" alt="Mobile Bookings 2" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-13.jpg?raw=true" alt="Mobile Bookings 3" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-14.jpg?raw=true" alt="Mobile Bookings 4" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-15.jpg?raw=true" alt="Mobile Bookings 5" width="200" />

</div>

Below are pages where the user can update profile info, change password, and see notifications.

<div style="display:flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">

<img src="https://bookcars.github.io/content/screenshots/mobileapp-16.jpg?raw=true" alt="Mobile Profile 1" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-17.jpg?raw=true" alt="Mobile Profile 2" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-18.jpg?raw=true" alt="Mobile Profile 3" width="200" />
<img src="https://bookcars.github.io/content/screenshots/mobileapp-19.jpg?raw=true" alt="Mobile Profile 4" width="200" />

</div>

---

That's it for the main pages of the mobile app.

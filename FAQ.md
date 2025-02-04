Here you can find a list of questions and answers relating to BookCars.

## Is BookCars free to use, or are certain features restricted?

BookCars is free and open source. BookCars is licensed under the [MIT License](https://github.com/aelassas/bookcars/blob/main/LICENSE). The license is permissive. This means that you have lots of permission and few restrictions. You have permission to use the code, to modify it, to publish it, make something with it and sell it, etc.

There are no locked or restricted features. If you deploy BookCars on your server, you can access all features available.

On demo links provided on GitHub, some features are locked. If you want to unlock these features, contact the [project owner](https://github.com/aelassas) by email.

##  Is it normal that even when the car is booked for a certain period of time, another person can still reserve it?

When the customer pays and books a car, the booking will be marked as Paid.

When he takes the car, the admin or supplier has to manually mark the booking as Reserved and the car as Fully booked from the admin dashboard.

Once the car is marked as Fully booked, it will no longer be listed in search results. And thus, another person can no longer still reserve it.

Once the customer returns the car back and the car is available for pick up again, the admin or supplier has to manually mark the car as Available by unchecking Fully Booked from the admin dashboard.

For some suppliers, they have for example a car named SUV or Similar. So the same car refers to many vehicles, it can be 2, 3 or even more. In this case, they don't mark the car as fully booked until the number of cars they have is reached.

## Is there a link to make donations?

Yes, of course. You can donate through [GitHub Sponsorship](https://github.com/sponsors/aelassas) (one-time or monthly), [PayPal](https://www.paypal.me/aelassaspp), or [Buy Me a Coffee](https://buymeacoffee.com/aelassas). Even a simple star on the [GitHub repository](https://github.com/aelassas/bookcars) helps spread the word and is greatly appreciated.

## How can I hide suppliers from the frontend?

`VITE_BC_HIDE_SUPPLIERS` setting allows to toggle supplier visibility in the frontend.

To hide suppliers from the frontend, simply set it to `true` in *frontend/.env*:
```
VITE_BC_HIDE_SUPPLIERS=true
```

Then re-run the frontend if you are in a development environment or redeploy the frontend if you are in a production environment.
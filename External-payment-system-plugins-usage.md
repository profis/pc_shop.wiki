Plugins and configuration
=========================

At the moment there are three plugins that add support for online payment:

- [pc_shop_payment_web2pay](https://github.com/profis/pc_shop_payment_web2pay)
- [pc_shop_payment_paypal](https://github.com/profis/pc_shop_payment_paypal)
- [pc_shop_payment_robokassa](https://github.com/profis/pc_shop_payment_robokassa)

After downloading and enabling needed plugins you have to enter their configuration (API signatures ans similar information). This can be done in "Settings" module of admin area. You'll have to find and change settings of corresponding plugins by their names and set the values. Also you can enable test mode by setting plugin's `*_test` option value to 1. **In test mode no real payment is made so be careful not to leave it turned on in production environment.**

Redirect and callback links
===========================

PC_shop supports three types of special links for online payment plugins:

- Accept: a link where the client must be redirected after a successful payment.
- Cancel: a link where the client must be redirected in case of payment cancellation.
- IPN: a link where the payment system sends notification about complete payments.

Not necessarily all online payment plugins support all three links. Use only links that are required by the payment system.

All three links are similar and have following format:

`http://<domain>/<shop_user_friendly_url>/order/<action>/<payment_option>/`

where:

- `<domain>` is the domain of your website and optionally path to the subdirectory where the website is contained within that domain. For example: `example.com` or `example.com/my-site`.
- `<shop_user_friendly_url>` is the text in "User friendly URL" field of the page in the site tree that has pc_shop controller assigned. For example: `my-shop`.
- `<action>` is one of three possible actions: `online_payment_accept`, `online_payment_cancel` or `online_payment_callback`.
- `<payment_option>` is the code of the online payment plugin. "web2pay" for "pc_shop_payment_web2pay", "paypal" for "pc_shop_payment_paypal", etc.

Here's an example of links for robokassa:

- Accept: `http://example.com/my-shop/order/online_payment_accept/robokassa/`
- Cancel: `http://example.com/my-shop/order/online_payment_cancel/robokassa/`
- IPN: `http://example.com/my-shop/order/online_payment_callback/robokassa/`

**Please note, that if the page of the shop changes it's friendly URL you might need to update settings in used payment systems.**
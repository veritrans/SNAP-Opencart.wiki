**Credit card BIN promo** is a feature that allows merchant to offer a promotion deal in accordance with the issuing bank. Merchant can use the first 1-8 digits of the credit card or simply use the bank name to utilize the BIN Promo feature.

**Note:** If you have not installed the plugin, you can click [here](https://github.com/veritrans/SNAP-Opencart/wiki/01---Credit-card-fullpayment-and-other-payment-methods) for plugin installation tutorial.

## Credit card BIN Promo

1. Go to **Extension - Payments** menu in OpenCart admin page.
2. Find **Snap BIN Filter** module.
3. Install, then Edit all necessary information.

   ![snap-OC4](https://github.com/yocki-s/image-snap-repo/blob/master/image/snap-open4.png)

## Create coupon discount

Please follow below step to make coupon discount configuration:

1. [Download](http://www.opencart.com/index.php?route=extension/extension/info&extension_id=5040) this 3rd party plugin (not developed by Veritrans, credit to fabiom7).
2. Unzip the downloaded package.
3. Go to **Admin - Extensions - Extension Installer**, and click **Upload** button, after that please Select: `upload.ocmod.zip`.
4. Go to **Admin - Extensions - Modifications** and Click **Refresh** button.
5. Go to **Admin - System - Users - User Group** and Edit the **Top Administrator group**. Check all boxes, and save.
6. Go to **Admin - Extension - Order Totals - PayCharge**, click **Install**. After the installation done, you can click **Edit**.

   Please refer to below picture for the next steps :

   ![snap-OC5](https://github.com/yocki-s/image-snap-repo/blob/master/image/snap-open5.png)

7. Please fill value of Status field with `Enabled`.
8. On Rules column, please choose `Snap BIN Filter`.
9. On Charge/Discount column, you can fill it with percentage of discount as per your desired (example : -20).
10. On Description column, you can fill it with discount description that will be seen by your customer.
11. After that, please click **Save**.





##### What is CC BIN Number?
CC BIN Number is The first 6 digits of a credit card number, These identify the institution that issued the card to the card holder.
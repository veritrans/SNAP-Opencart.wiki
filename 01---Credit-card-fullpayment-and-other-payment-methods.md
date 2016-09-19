## Installation

### Minimum Requirement

- This plugin is tested with Opencart v2.0, 2.1, 2.2
- PHP v5.4 or greater
- MySQL v5.0 or greater


### Manual Installation

1.	Download and extract the plugin from this repository.
2.	Locate the root OpenCart directory of your shop via FTP connection.
3.	Copy the **admin, catalog** and **system** folders to your OpenCart's root folder, and merge it.
4.	Go to **Extension - Payments** menu in OpenCart admin page.
5.	Find and install Veritrans module to activate plugin.
6.	In Veritrans module, click **Edit** to enter plugin page.
        - Fill **Title** with text button that you want to display to customer
        - Select **Environment**. Sandbox is for testing transaction and Production is for real transaction
        - Fill **Client and Server key**. You can find this credential on Veritrans MAP Dashboard.

        ![OC Settings](https://github.com/yocki-s/image-snap-repo/blob/master/image/snap-open1.png)

### Veritrans MAP Configuration

1. Login to your Veritrans MAP Dashboard.
2. Select your environment (sandbox or production).
3. Go to **Settings - Configuration**
   * Insert`http://[your-site-url]/index.php?route=payment/snap/payment_notification ` as your Payment Notification URL.
   * Insert `http://[your-site-url]/index.php?route=payment/snap/landing_redir& ` as your Finish, Pending and Error Redirect URL.
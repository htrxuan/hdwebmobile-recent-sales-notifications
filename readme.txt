=== HDWebmobile Recent Sales Notifications ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: social proof, sales notification, fomo, recent sales popup, sales popup
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show a "Someone just bought..." popup built from your real recent orders on the server, with no public endpoint a browser can call for order data.

== Description ==

HDWebmobile Recent Sales Notifications shows a small popup cycling through your recent real orders -- "Someone bought {Product} 2 hours ago". It's built from your store's own completed and processing orders, with no setup beyond turning it on.

= Key Features =
* A small, unobtrusive "Someone just bought..." popup cycling through recent orders
* Configurable look-back window, display duration, and interval between notifications
* Optional (off by default) approximate country -- never anything more precise
* No custom database table; results are cached briefly so nothing hits the database on every page view
* Bottom-left or bottom-right placement

= Technical & Security Highlights =
* **No public order data.** The popup list is built on the server when the page loads. There is no endpoint that returns orders.
* **Minimal details.** Only the product name, its link and a relative time are shown. Never customer names, emails, addresses or totals.
* **Location off by default.** If you turn it on, only the billing country is shown.
* **Plain text only** in the popup.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Shows only the first product from each order, not every item
* No per-product opt-out of appearing in notifications in this version
* No admin preview beyond viewing the live storefront

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-recent-sales-notifications/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-recent-sales-notifications/) first so it can be fixed.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-recent-sales-notifications` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Recent Sales Notifications**, tick "Enable", and save.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
The popup is added to the page footer with its own small stylesheet, so it works with classic and block themes alike.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Turn it on =
On the Recent Sales Notifications tab, tick "Enable" and save. The popup starts appearing on your storefront using your store's own recent orders -- no further configuration required.

= 2. (Optional) Tune it =
Adjust the look-back window, how many notifications to cycle through, and how long each one shows.

== Screenshots ==

1. The recent-sales popup on the storefront.
2. The settings tab under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: server-rendered recent-sales popup with no live data-fetching endpoint, showing only a product name, relative time, and an optional, off-by-default, country-level location.

=== WP Media Categories ===
Contributors: johnjamesjacoby, stuttter
Tags: media, library, attachments, categories, organization
Requires PHP: 7.4
Requires at least: 6.4
Tested up to: 7.2
Stable tag: 2.2.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Donate link: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=9Q4F4EL5YJ62J

Organize Media Library attachments with categories and filter them in list and grid views.

== Description ==

Add categories to media & attachments.

= Main Features =

* Control media categories the same way as post categories.
* Filter the Media Library by category, in both the list and grid views.

= Also checkout =

* [WP Chosen](https://wordpress.org/plugins/wp-chosen/ "Make long, unwieldy select boxes much more user-friendly.")
* [WP Term Order](https://wordpress.org/plugins/wp-term-order/ "Sort taxonomy terms, your way.")
* [WP Term Authors](https://wordpress.org/plugins/wp-term-authors/ "Authors for categories, tags, and other taxonomy terms.")
* [WP Term Colors](https://wordpress.org/plugins/wp-term-colors/ "Pretty colors for categories, tags, and other taxonomy terms.")
* [WP Term Icons](https://wordpress.org/plugins/wp-term-icons/ "Pretty icons for categories, tags, and other taxonomy terms.")
* [WP Term Visibility](https://wordpress.org/plugins/wp-term-visibility/ "Visibilities for categories, tags, and other taxonomy terms.")
* [WP User Groups](https://wordpress.org/plugins/wp-user-groups/ "Group users together with taxonomies & terms.")
* [WP User Activity](https://wordpress.org/plugins/wp-user-activity/ "The best way to log activity in WordPress.")
* [WP User Avatars](https://wordpress.org/plugins/wp-user-avatars/ "Allow users to upload avatars or choose them from your media library.")
* [WP User Profiles](https://wordpress.org/plugins/wp-user-profiles/ "A sophisticated way to edit users in WordPress.")
* [WP User Signups](https://wordpress.org/plugins/wp-user-signups/ "A sophisticated way to edit users in WordPress.")

== Installation ==

* Download and install using the built in WordPress plugin installer.
* Activate in the "Plugins" area of your admin by clicking the "Activate" link.
* No further setup or configuration is necessary.

== Screenshots ==

1. List
2. Grid
3. Edit
4. Modal

== Frequently Asked Questions ==

= Where can I get support? =

The WordPress support forums: https://wordpress.org/support/plugin/wp-media-categories/

= Where can I find documentation? =

http://github.com/stuttter/wp-media-categories/

== Changelog ==

= [2.2.2] - 2026-12-04 =
* Declare compatibility with WordPress 7.2.
* Add locked PHPCS and PHPStan regression gates.

= [2.2.1] - 2026-09-16 =
* Require WordPress 6.4 or newer

= [2.2.0] - 2026-09-14 =
* Require the Media Library bulk-action nonce before changing attachment categories (CVE-2025-60134)
* Require PHP 7.4 or newer
* Correct attachment-query pagination metadata
* Preserve media-library loading behavior introduced in WordPress 5.8
* Accept taxonomy names and taxonomy objects in the count callback
* Use prepared count queries and current taxonomy-query signatures
* Preserve percent-encoded and non-Latin category slugs in Media Library filters and redirects
* Keep bulk category actions available through the current WordPress footer-script lifecycle
* Harden Media Library and widget data for their HTML and JavaScript output contexts
* Reject malformed bulk-action values without PHP 8 type errors
* Correct category-widget redirect URLs containing ampersands

= [2.1.0] - 2020-05-13 =
* Improve compatibility with PHP7.2+
* Improve shortcode implementation

= [2.0.0] - 2018-06-05 =
* Fix bug where count could target wrong taxonomy
* Fix bug where dropdown widget URL used wrong taxonomy slug

= [1.1.0] - 2016-09-28 =
* Fix "no_category" admin filtering

= [1.0.1] - 2016-09-06 =
* Fix theme-side search interference
* Improve performance of "no_category" filtering

= [1.0.0] - 2016-09-06 =
* Fix bulk edits
* Move files into subdirectory for improved mu-plugins support

= [0.1.1] - 2015-10-28 =
* Improve media grid layout

= [0.1.1] - 2015-10-21 =
* Initial release

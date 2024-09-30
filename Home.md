# Overview

Demo Video

https://www.loom.com/share/1e910e46a9fd4c189a2a3bb26d1056bd?sid=5590171a-bd97-41c9-ba65-654e57f95f1e

# Testing

### Initial Zip

- [give-cloudflare-turnstile.zip](https://github.com/user-attachments/files/17192072/give-cloudflare-turnstile.zip)


### Cloudflare instructions

1. Log in to your Cloudflare dashboard and select your account.
2. Go to Turnstile and create a new Turnstile widget.
3. Copy the site key and the secret key to use in the GiveWP settings.

### GiveWP Setup instructions

Currently you can turn this on programmatically or using settings:

Settings
<img width="1512" alt="Screenshot 2024-09-30 at 11 02 28 AM" src="https://github.com/user-attachments/assets/1585af9c-12bf-4abf-950b-c6ab1d38923c">

Or add the following to a mu-plugin or functions file:
```php
add_filter('give_cloudflare_turnstile_enabled', '__return_true');
```

Replace the following API keys with your Cloudflare Turnstile Site Key and Secret Key to add in `wp-config.php`:
(The current values are for testing purposes only.)

You can also test out test keys:
https://developers.cloudflare.com/turnstile/troubleshooting/testing/

```php
define('GIVE_TURNSTILE_SITE_KEY', '0x4AAAAAAAkKVAClSfWgKKSy');
define('GIVE_TURNSTILE_SECRET_KEY', '0x4AAAAAAAkKVKxbDHB4JJNJy-Laa1brdLM');
```

Create a v3 form and you should see the widget before the submit button (unless it's in invisible mode)

<img width="672" alt="Screenshot 2024-09-20 at 11 02 04 AM" src="https://github.com/user-attachments/assets/d874b1fc-fd24-464e-9e56-e68a1affbd7f">

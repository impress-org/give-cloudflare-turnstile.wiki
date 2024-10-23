# Overview

Demo Video

https://www.loom.com/share/1e910e46a9fd4c189a2a3bb26d1056bd?sid=5590171a-bd97-41c9-ba65-654e57f95f1e

# Testing

### Initial Zip

(Generated 10/23/24)
- [givewp-cloudflare-turnstile](https://github.com/impress-org/givewp-cloudflare-turnstile/actions/runs/11481960378/artifacts/2094031725)


### Cloudflare instructions

1. Log in to your Cloudflare dashboard and select your account.
2. Go to Turnstile and create a new Turnstile widget.
3. Copy the site key and the secret key to use in the GiveWP settings.


<img width="1508" alt="Screenshot 2024-10-02 at 4 46 46 PM" src="https://github.com/user-attachments/assets/969d633d-8e65-43a9-8f0f-7d8b0ece93ba">


### GiveWP Setup instructions

**Settings**

<img width="1511" alt="Screenshot 2024-10-01 at 12 40 43 PM" src="https://github.com/user-attachments/assets/613bb782-d863-4966-9b15-9640f4d7a00c">


***


Now, create a v3 form and you should see the widget before the submit button (unless it's in invisible mode)

<img width="672" alt="Screenshot 2024-09-20 at 11 02 04 AM" src="https://github.com/user-attachments/assets/d874b1fc-fd24-464e-9e56-e68a1affbd7f">


***


Alternatively, you can turn use programmatic settings:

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

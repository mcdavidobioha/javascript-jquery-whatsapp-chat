# jQuery WhatsApp Chat

A floating contact widget for an HTML page. A visitor enters their name, subject, and message, then the widget opens WhatsApp with a draft. The visitor must send it in WhatsApp; the widget has no backend or chat inbox.

![Flow from the webpage widget to a draft in WhatsApp](docs/overview.svg)

## Quick start

Copy `whatsapp-chat.css` and `whatsapp-chat.js` into your site. Load Bootstrap CSS for the form styling and jQuery before the widget script. Call `startchat()` once per page with your WhatsApp number in international format, using digits only.

```html
<!-- In <head> -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<link rel="stylesheet" href="whatsapp-chat.css">

<!-- Before </body> -->
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="whatsapp-chat.js"></script>
<script>
  startchat('12025550123'); // Example only — replace with your own number.
</script>
```

Open the page, click the floating icon, fill in all three fields, and select **Start Chat**. Your browser must allow the WhatsApp window to open.

## Before using it on a live site

- The original avatar is not bundled. Provide an image at `core/assets/img/chat/latte.jpeg` relative to the page, or change the path in `whatsapp-chat.js`.
- The stylesheet loads icons and the chat background from external URLs. It also includes some global Bootstrap style overrides; check how it looks alongside your existing buttons.
- The current implementation uppercases the draft and does not fully URL-encode it. Encode the message before using the widget with arbitrary visitor input.
- The “Typically replies in seconds” label is static copy, not a live status. Edit it to reflect your actual response time.

Looking for the React version? See the separate [WhatsApp Chat Widget for React](https://github.com/mcdavidobioha/typescript-whatsapp-chat-widget-react) repository.

## License

[MIT](LICENSE).

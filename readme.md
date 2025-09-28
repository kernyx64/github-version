# iOS 26 Liquid Glass Theme for Homepage

A modern, glassmorphism-inspired theme that brings iOS 26's liquid glass aesthetic to your Homepage dashboard.

![Homepage iOS 26 Theme](https://i.imgur.com/kR9uxZO.png)


## Installation

1. Clone this repository or download the files
2. Copy the configuration files to your Homepage config directory
3. Add your background image to `config/images/background.png`
4. Update `custom.css` in your Homepage configuration
5. Restart your Homepage container

### Customization

Update the following placeholders in your configuration:

- Replace `your_username` and `your_password` with actual credentials
- Update `your_api_token_here` with real API tokens
- Change service URLs and IP addresses to match your setup
- Add your logo to `/icons/your-logo.png`

## Background Image

Place your background image in `config/images/background.png`. The theme includes blur and opacity settings that can be adjusted in `settings.yaml`:

```yaml
background:
    image: /images/background.png
    blur: md
    opacity: 65
    brightness: 50
``

@author Kernyx64
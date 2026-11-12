# Makki AutoCare Website

This is the official website for the Makki AutoCare mobile application. It contains the privacy policy, terms and conditions, and contact information for the app.

## Structure

The website consists of the following pages:

- `index.html` - Home page
- `privacy-policy.html` - Privacy Policy page
- `terms.html` - Terms & Conditions page
- `contact.html` - Contact page

## Deployment Instructions

### Option 1: Traditional Web Hosting

1. Upload all files and folders to your web hosting server using FTP or your hosting provider's file manager.
2. Make sure the domain (e.g., makkiautocare.com) is properly configured to point to the directory where you uploaded the website files.

### Option 2: GitHub Pages

1. Create a new GitHub repository.
2. Upload all website files to the repository.
3. Go to repository Settings > Pages.
4. Select the branch containing your website files (usually `main` or `master`).
5. Click Save, and GitHub Pages will provide you with a URL where your site is published.
6. For a custom domain, follow GitHub's instructions to configure your domain settings.

### Option 3: Netlify or Vercel (Recommended for Easy Deployment)

#### Netlify:

1. Sign up for a Netlify account at [netlify.com](https://www.netlify.com/).
2. Drag and drop the entire website folder to Netlify's upload area.
3. Netlify will automatically deploy your site and provide a URL.
4. For a custom domain, go to Site settings > Domain management > Add custom domain.

#### Vercel:

1. Sign up for a Vercel account at [vercel.com](https://vercel.com/).
2. Install the Vercel CLI: `npm i -g vercel`
3. Navigate to your website directory in the terminal.
4. Run `vercel` and follow the prompts.
5. For a custom domain, go to Project settings > Domains and add your domain.

## Customization

### Images

Replace the placeholder images in the `images` folder with your actual images:

- `logo.png` - Your app logo
- `hero-image.png` - Screenshot or mockup of the app for the hero section
- `app-screens.png` - Multiple screenshots of the app for the about section
- `google-play.png` - Google Play Store badge

### Colors

The website uses a color scheme that matches the Makki AutoCare mobile app. If you need to change the colors, edit the CSS variables at the top of `css/styles.css`:

```css
:root {
    --primary-color: #E53935; /* Vibrant red */
    --primary-light: #FF6F60;
    --primary-dark: #AB000D;
    --secondary-color: #8BC34A; /* Fresh green */
    --accent-color: #FF8A65; /* Coral orange */
    /* ... other colors ... */
}
```

## Contact

For any questions or support regarding this website, please contact:

- Email: support@bizcare.pk
- Makki Oil Store: +92 304 1111406
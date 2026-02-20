# GigTune Support Pages

This repository hosts the public support and legal pages for **GigTune**, an iOS application designed to manage setlists, songs, and live gigs for musicians.

## Purpose

The primary purpose of this repository is to serve static HTML pages required by Apple for the App Store submission process. These pages include:

*   **[Privacy Policy (`privacy-policy.html`)](./privacy-policy.html):** A document explaining our commitment to user privacy, emphasizing that GigTune is a 100% serverless, local-first application that does not collect or transmit personal data to our own servers.
*   *(Future pages, such as Terms & Conditions or Support contact info, may be added here).*

By hosting these pages here, we ensure they are always accessible, transparent, and easy to update.

To use these pages in App Store Connect (e.g., for the "Privacy Policy URL" field), you need a public link. We use **GitHub Pages** to host these files.

### Your App Store Connect URLs

When submitting the app to the App Store, here are the direct URLs you should use:

*   **Privacy Policy URL:**  
    👉 `https://mdelamata.github.io/gigtune-support/privacy-policy.html`

*   **Support URL (Optional - Root):**  
    👉 `https://mdelamata.github.io/gigtune-support/`
    *(This points to the `index.html` file to prevent 404 errors when visitors go to the root domain).*

### Setup Instructions (If needed again):

1.  Make sure this repository is public.
2.  Go to the repository **Settings**.
3.  Navigate to **Pages** in the left sidebar.
4.  Under **Build and deployment**, select **Deploy from a branch**.
5.  Select your main branch (e.g., `main`) and leave the folder as `/ (root)`.
6.  Click **Save**. It will be live at `https://mdelamata.github.io/gigtune-support/` in a few minutes.

# Investment Tracker

A single-page web app to track your investments, monthly investments (SIPs, recurring deposits) and total wealth, with a wealth goal shown as a rocket climbing to the moon.

Works on desktop and mobile browsers. No server, no sign-up, no build step: it's one `index.html` file.

## Features

- **Investments:** add what you own with the amount invested and its current value; see gain and return.
- **Monthly investments:** set up SIPs with an amount and due day; tap **Pay** each month and the amount is added to the linked investment.
- **Wealth goal:** set a target; a full-screen rocket shows how far you've come each time you open the app. The ring in the top bar shows your progress on every page.
- **Projection:** see where your wealth could be with an expected return, years and a yearly top-up.
- **Custom categories**, **₹ INR / $ USD**, light and dark mode.
- **Step-by-step guide** for first-time visitors; replay it with the **?** button in the top-right corner or from Settings.
- **Export / import:** Excel (.xlsx) or a full backup (.json).

## Where your data is stored

Everything is saved in your browser's local storage on the device you use. Nothing is sent to a server.

- Each visitor to the site has their own separate data.
- Clearing browser data, or using private/incognito mode, removes it.
- Use **Settings → Export backup (.json)** regularly, and **Import** to restore it or move it to another device.
- Data belongs to the exact web address. If you change the address (rename the repo, add a custom domain), export first and import at the new address.

## Publish on GitHub Pages (free)

1. Create a new repository on GitHub, e.g. `investment-tracker` (public).
2. Upload `index.html` and this `README.md` to the repository (**Add file → Upload files**, then **Commit changes**).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute or two the app is live at:
   `https://<your-username>.github.io/<repository-name>/`

To update the app later, upload the new `index.html` over the old one.

## Run on your computer

Double-click `index.html` to open it in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Notes

- Excel export/import loads the SheetJS library from cdnjs, so it needs an internet connection. JSON export/import works offline.
- Fonts load from Google Fonts; without internet the app falls back to system fonts.

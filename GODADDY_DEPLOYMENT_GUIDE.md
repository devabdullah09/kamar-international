# GoDaddy Deployment Guide for Next.js Application

## Prerequisites

- Your Next.js application has been built and exported (✅ Completed)
- Access to your GoDaddy account
- Your domain `kamarint.com` is already registered with GoDaddy

## Deployment Steps

### Option 1: Using GoDaddy File Manager (Recommended for beginners)

1. **Access GoDaddy File Manager**

   - Log into your GoDaddy account
   - Navigate to your domain `kamarint.com`
   - Look for "File Manager" or "Hosting" in your domain management panel
   - Click on "File Manager" to access your website's file system

2. **Navigate to Public Directory**

   - In File Manager, navigate to the `public_html` folder (this is where your website files should go)
   - If you don't see `public_html`, look for `www` or `htdocs` folder

3. **Clear Existing Files (if any)**

   - Delete any existing files in the `public_html` folder to avoid conflicts
   - Keep a backup if you have important existing files

4. **Upload Your Application Files**

   - Upload ALL contents from the `out` folder in your project
   - This includes:
     - `index.html` (your homepage)
     - `_next` folder (JavaScript and CSS files)
     - All other HTML files and assets
     - Images, videos, and other static files

5. **Verify Upload**
   - Make sure all files are uploaded correctly
   - Check that the `_next` folder structure is preserved

### Option 2: Using FTP Client (For advanced users)

1. **Get FTP Credentials**

   - In your GoDaddy hosting panel, find FTP settings
   - Note down: FTP server, username, password, and port (usually 21)

2. **Use FTP Client**
   - Download and install an FTP client like FileZilla
   - Connect using your FTP credentials
   - Navigate to `public_html` folder
   - Upload all contents from the `out` folder

### Option 3: Using cPanel File Manager

1. **Access cPanel**

   - Log into your GoDaddy account
   - Find and click on "cPanel" or "Hosting Control Panel"

2. **Open File Manager**

   - In cPanel, find and click "File Manager"
   - Navigate to `public_html` folder

3. **Upload Files**
   - Use the "Upload" button to upload a ZIP file of your `out` folder contents
   - Extract the ZIP file in `public_html`
   - Or upload files individually

## Important Notes

### File Structure

Your uploaded files should look like this in `public_html`:

```
public_html/
├── index.html
├── _next/
│   ├── static/
│   └── ...
├── contact/
│   └── index.html
├── services/
│   └── index.html
├── department/
│   └── index.html
├── location/
│   └── index.html
├── favicon.ico
├── logo.png
├── hero.mp4
└── ... (other assets)
```

### Domain Configuration

- Your domain `kamarint.com` should automatically point to the files in `public_html`
- If it doesn't work immediately, wait 24-48 hours for DNS propagation
- You can test by visiting `http://kamarint.com` (or `https://` if SSL is enabled)

### SSL Certificate (Recommended)

- GoDaddy usually provides free SSL certificates
- Enable SSL in your hosting control panel
- This will make your site accessible via `https://kamarint.com`

## Troubleshooting

### If your site doesn't load:

1. Check that all files are in the correct directory (`public_html`)
2. Verify that `index.html` is in the root of `public_html`
3. Check file permissions (should be 644 for files, 755 for folders)
4. Clear browser cache and try again

### If images don't load:

1. Ensure all image files are uploaded
2. Check that file paths in your code are correct
3. Verify file permissions

### If CSS/JS doesn't work:

1. Make sure the `_next` folder is uploaded completely
2. Check that all files in `_next/static` are present
3. Verify file permissions

## Testing Your Deployment

1. Visit `http://kamarint.com` (or `https://kamarint.com`)
2. Test all pages: `/contact`, `/services`, `/department`, `/location`
3. Check that all images and videos load correctly
4. Test on different devices and browsers

## Next Steps After Deployment

1. **Set up Google Analytics** (if needed)
2. **Configure SEO settings**
3. **Set up email forwarding** (if contact form is used)
4. **Monitor site performance**

## Support

If you encounter issues:

1. Check GoDaddy's hosting documentation
2. Contact GoDaddy support
3. Verify your domain DNS settings

---

**Note**: This guide assumes you're using GoDaddy's shared hosting. If you're using a different hosting plan (VPS, dedicated, etc.), the process may vary slightly.

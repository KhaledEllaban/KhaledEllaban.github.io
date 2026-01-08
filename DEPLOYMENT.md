# How to Get a Free Domain & Host Your Portfolio

Since I am an AI running on your local machine, I cannot register a domain name for you directly. However, detailed below are the best ways to host your portfolio for **free** and get a professional-looking web address (domain).

## Option 1: GitHub Pages (Recommended for Developers)
**Best for:** Showing you know how to use Git.
**URL you get:** `yourusername.github.io`

1.  **Create a GitHub Repository**:
    *   Go to [GitHub.com](https://github.com) and sign in.
    *   Create a new repository named `username.github.io` (replace `username` with your actual GitHub username).
2.  **Upload Your Files**:
    *   Initialize a git repo in your project folder:
        ```bash
        git init
        git add .
        git commit -m "Initial commit"
        ```
    *   Push your code to GitHub:
        ```bash
        git remote add origin https://github.com/yourusername/username.github.io.git
        git branch -M main
        git push -u origin main
        ```
3.  **Go Live**:
    *   GitHub will automatically host this repository at `https://yourusername.github.io`.
    *   It may take 1-2 minutes to appear.

## Option 2: Netlify (Easiest)
**Best for:** Drag-and-drop simplicity.
**URL you get:** `your-name.netlify.app`

1.  Go to [Netlify.com](https://www.netlify.com) and sign up.
2.  Once logged in, look for the box that says **"Drag and drop your site output folder here"**.
3.  Drag your entire project folder (`d:\test` or wherever your files are) into that box.
4.  **Done!** Netlify will give you a live URL immediately.
5.  **Change Domain**: Click "Site Settings" > "Change site name" to customize the part before `.netlify.app` (e.g., `khaled-portfolio.netlify.app`).

## Option 3: Vercel
**Best for:** High performance and integration with Next.js (if you upgrade later).
**URL you get:** `project-name.vercel.app`

1.  Go to [Vercel.com](https://vercel.com) and sign up using your GitHub account.
2.  Click "Add New..." -> "Project".
3.  Import the GitHub repository you created in Option 1.
4.  Click **Deploy**.
5.  Vercel will build your site and give you a live URL.

## Getting a "Real" (.com) Domain
If you want a custom domain like `khaledellaban.com`, you typically must pay (~$10-15/year).
1.  Buy the domain from a registrar like **Namecheap**, **Google Domains**, or **GoDaddy**.
2.  In your hosting provider (GitHub/Netlify/Vercel), go to "Domain Settings" and follow the instructions to connect your new domain.

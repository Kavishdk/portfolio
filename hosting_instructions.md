# Hosting Instructions

Here are the steps to host your portfolio website for free on GitHub Pages or Netlify.

## Option 1: GitHub Pages (Recommended)

1.  **Create a GitHub Repository:**
    *   Go to [GitHub](https://github.com/) and sign in.
    *   Click the "+" icon in the top right and select "New repository".
    *   Name your repository (e.g., `my-portfolio`).
    *   Make sure it is **Public**.
    *   Click "Create repository".

2.  **Upload Your Files:**
    *   You can upload files via the command line or the web interface.
    *   **Web Interface:** Click "uploading an existing file" on the setup page. Drag and drop `index.html`, `style.css`, and `script.js`. Commit the changes.
    *   **Command Line:**
        ```bash
        git init
        git add .
        git commit -m "Initial commit"
        git branch -M main
        git remote add origin https://github.com/YOUR_USERNAME/my-portfolio.git
        git push -u origin main
        ```

3.  **Enable GitHub Pages:**
    *   Go to your repository **Settings**.
    *   Click on **Pages** in the left sidebar.
    *   Under "Build and deployment", select **Source** as "Deploy from a branch".
    *   Under "Branch", select `main` and `/ (root)`.
    *   Click **Save**.

4.  **View Your Site:**
    *   Wait a minute or two. Refresh the page.
    *   You will see a link like `https://YOUR_USERNAME.github.io/my-portfolio/`. Click it to view your live site!

## Option 2: Netlify (Easiest Drag-and-Drop)

1.  **Sign Up:**
    *   Go to [Netlify](https://www.netlify.com/) and sign up (you can use your GitHub account).

2.  **Deploy:**
    *   Once logged in, go to the "Sites" tab.
    *   You will see a box that says "Drag and drop your site output folder here".
    *   Drag the folder containing your `index.html`, `style.css`, and `script.js` files into that box.

3.  **Done!**
    *   Netlify will upload and deploy your site instantly.
    *   You will get a random URL (e.g., `jolly-beaver-123456.netlify.app`).
    *   You can change the site name in "Site settings" > "Change site name".

## Important Notes

*   **Images:** Make sure you replace the placeholder images with your actual photos.
*   **Resume:** Update the "Download Resume" button in `index.html` to point to your actual resume PDF file (e.g., `<a href="resume.pdf" ...>`). You'll need to upload `resume.pdf` to your repository/folder as well.
*   **Links:** Update the social media links and email address in the Contact section.

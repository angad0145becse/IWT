# Lab 22 Walkthrough: Publishing the Portfolio on GitHub Pages

## Preparing the Site Root

My static portfolio in `lab-22.html` ("Angad Singh Sidhu | GitHub Pages Portfolio") already contains the deployment command reference and relies strictly on relative paths so assets work under a project subpath on GitHub Pages. Before pushing, copy `lab-22.html` into a clean repository folder and rename the entry file to `index.html` alongside any linked files so GitHub Pages serves it automatically at the site root.

## Publishing Steps

1. Sign in to GitHub and create a public repository (for example, `iwt-practicals`).
2. Place `index.html` (from `lab-22.html`) and its supporting assets inside your local folder, then run these Git commands in PowerShell:

```powershell
git init
git add .
git commit -m "Initial site deployment"
git branch -M main
git remote add origin https://github.com/angadsidhu/iwt-practicals.git
git push -u origin main
```

3. Open the repository on GitHub, go to **Settings -> Pages**, and set **Source** to `Deploy from a branch`.
4. Choose the `main` branch and `/ (root)` directory, then click **Save**.
5. Wait one to two minutes for the Pages build job in the **Actions** tab to finish, then visit `https://<username>.github.io/<repository>/`.

## Verifying the Live Site

Once the URL opens in Chrome, launch DevTools (**Network** tab) and reload the page. Confirm that the main HTML document returns `200 OK`, no `404` asset errors appear in the Console, and the mobile layout fits cleanly without horizontal scrolling. Remember to replace the sample GitHub username and repository name in the remote URL with your active account details before pushing.

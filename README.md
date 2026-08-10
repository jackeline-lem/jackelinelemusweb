# Jackeline Lemus — UX Portfolio

Static portfolio site for **Jackeline Lemus — UX Designer · Research + Data**.

## Project structure

```text
jackeline-ux-portfolio/
├── index.html          # Homepage
├── kipp/
│   └── index.html      # KIPP Cell Phone Discovery case study
├── usda/
│   └── index.html      # USDA Project Health Dashboard case study
├── resume.pdf          # ADD YOUR FINAL RESUME HERE before deployment
├── robots.txt
├── .gitignore
└── README.md
```

The portfolio images are embedded directly in the HTML files, so there is no image-asset folder to manage.

## One thing to add before publishing

Place the final traditional resume PDF in the project root and name it exactly:

```text
resume.pdf
```

The homepage **View résumé** link is already wired to that file and opens it in a new browser tab.

## Preview locally in VS Code

### Option A — VS Code Live Server
1. Open this folder in VS Code.
2. Install/open the **Live Server** extension if you use it.
3. Open `index.html` with Live Server.

### Option B — built-in Python server
From the project folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Push to GitHub

From the project folder:

```bash
git init
git add .
git commit -m "Launch UX portfolio"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## Deploy to Vercel

1. Push this folder to GitHub.
2. In Vercel, choose **Add New → Project**.
3. Import the GitHub repository.
4. This is a plain static HTML/CSS/JS site, so no framework or build command is required.
5. Deploy.

Once the GitHub repository is connected, future pushes can trigger new deployments automatically.

## Routes

- `/` — homepage
- `/kipp/` — KIPP case study
- `/usda/` — USDA case study
- `/resume.pdf` — traditional resume PDF

## Contact

Site email: `lemusjackeline721@gmail.com`

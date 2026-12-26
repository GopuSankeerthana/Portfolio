# Sankeerthana portfolio
Open this folder in VS Code. Install Node.js 22 LTS from https://nodejs.org if npm is missing. Restart VS Code, then run:

    npm install
    npm run dev

Open the URL printed in the terminal. Build with `npm run build` and preview with `npm run preview`.

Edit `src/data.js` for profile, skills, projects, education and certifications. Experience and activities are in `src/main.jsx`. No project URLs, GitHub account, dates for certifications or internship dates were supplied, so none are invented. The hero chart is decorative. Contact links open email, phone or LinkedIn. The site has no backend. Add your actual project links and resume PDF when available. To add a resume download, put it in public/resume.pdf and add `<a href="/resume.pdf" download>Download resume</a>` in the hero actions. Update index.html metadata and favicon as needed.

Deploy to Vercel or Netlify by importing the repository, using build command `npm run build` and output directory `dist`. No routing rewrites are needed.

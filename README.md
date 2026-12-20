# Arvind Kumar — Personal Branding Website (v7)

A responsive, single-page portfolio for a mechanical construction and project management professional. The website includes a professional portrait, seven project profiles, career history, education, and two downloadable PDFs.

## Deploy to GitHub + Vercel

1. Extract the ZIP and upload **all its files directly to the root of your GitHub repository**. Do not create a containing folder.
2. For an existing deployment, replace the previous files and remove the obsolete Arvind-Kumar-Cover-Letter.pdf, iim-lucknow-logo.png and scdl-logo.jpg if present.
3. In Vercel, import your GitHub repository (or use your existing project). Select the Other framework preset, retain the repository root, and leave the Build Command empty. If an output directory is required, use `.`.
4. Commit the changes and deploy. Verify the latest deployment and refresh your browser.

No package.json, installation, build process, API, backend, or external runtime assets are required. 

## File structure

- index.html — website content, project descriptions, education and contact links
- styles.css — responsive design, color tokens and layout
- script.js — mobile navigation, project filtering and copy actions
- profile-photo.webp — supplied professional portrait
- favicon.svg — personal initials icon
- tkil-logo.jpg, lt-construction-logo.png, mcnally-bharat-logo.png — employer branding images
- iim-lucknow-emblem.png, scdl-emblem.png, rtu-logo.webp, bter-emblem-source.webp — education identity images
- Arvind-Kumar-Public-CV.pdf — reformatted public CV
- Arvind-Kumar-Cover-Page.pdf — one-page recruiter profile and CV cover sheet
- vercel.json — static deployment configuration
- README.md — this file

Everything is at the repository root.

## Design system and content

The supplied L&T Construction-inspired design system informs the industrial blue/navy palette, yellow accent, typography, spacing, accessible controls, responsive grids and restrained card layout. The personal visual identity is original to Arvind Kumar; it is not an L&T corporate website. The introductory photo and display typography are scaled down from the prior version, with adaptations for mobile devices.

The navigation has one Education link, which leads to a reverse-chronological academic timeline: IIM Lucknow (pursuing), SCDL PGDBA (2022), B.Tech (2017), Diploma (2011), Class X (2008). Both postgraduate entries summarize practical career learning rather than semester/subject lists. IIM learning describes development objectives while the programme is in progress. The PGDBA uses the supplied Finance-focused curriculum; individual elective selections have not been confirmed. The B.Tech and Diploma descriptions summarize foundational education; check all credential details before publishing.

Recognition is integrated into the associated project profiles (IOCL and NTPC Mouda). The IOCL assignment ends in March 2026, matching the reported L&T tenure rather than the outdated Naukri Present label. McNally employment is represented as the separate periods in the supplied LinkedIn profile. Project descriptions do not include confidential project documents.

## Preview and edit

Open index.html directly, or run `python -m http.server 8000` in the extracted folder and visit http://localhost:8000. The mobile navigation, sector filters, project detail disclosure and PDF downloads operate without a backend.

- Edit profile, career, education, projects, and contact information in index.html.
- Edit design variables and responsive styles in styles.css.
- Edit interactive behavior in script.js.
- Replace the two PDFs using the existing filenames.
- Replace profile-photo.webp with your own portrait.
- For social sharing on your final domain, set og:image to the absolute URL of profile-photo.webp.

The education emblems are embedded in index.html for reliable display even if individual image uploads are missed; source image files are also bundled. To change an embedded emblem, update its image data in index.html.

## Image provenance

The images identify the relevant organizations; they do not imply affiliation beyond the stated education/employment or sponsorship or endorsement. All trademarks belong to their respective owners. Review logo-use guidelines before publishing.

- TKIL: published branding image from [Economic Times](https://m.economictimes.com/industry/renewables/tkil-industries-ties-up-with-switzerland-based-sohhytec-plans-green-hydrogen-plant-in-india-next-year/articleshow/124190946.cms).
- L&T Construction: [official website image](https://www.lntecc.com/images/landt-logo.png).
- McNally Bharat Engineering: [official website image](https://mcnallybharat.com/wp-content/themes/mcnally/assets/images/logo.png).
- IIM Lucknow: [official website footer emblem](https://www.iiml.ac.in/themes/awesome_zymphonies_theme/images/foot-logo.png).
- SCDL: emblem extracted from the cover of its [official 2022 Exam Handbook](https://login.scdl.net/PDFS/ExamHandbookAY2022.pdf).
- RTU Kota: [publicly reproduced emblem](https://img.xuanxiao.org/images/institutions/30022/logo.webp), visually cross-checked with the RTU curriculum reference at https://rtu.ac.in/index/Adminpanel/Images/Media/17062024114935-media.pdf.
- BTER Jodhpur: red-and-white board seal displayed via a CSS crop of the intact [published reference image](https://img2.freejobalert.com/freejobalert/2025/06/bter-time-table-2025-announced-techedurajasthangovin-details-here-683e9d285962749441324-1200.webp) from [FreeJobAlert](https://www.freejobalert.com/articles/bter-time-table-2025-announced-3011239). Official standalone RTU/BTER image downloads could not be obtained; use institution-supplied originals if available.
- Profile photo: supplied by Arvind Kumar.

## Privacy and review

The site and PDF documents intentionally include the requested personal professional email, telephone and LinkedIn URL. Once deployed, these are public. Salary, residential address, date of birth, family and other private profile details are omitted. The CV is a public-facing reformatted version based on the supplied professional information. Review the qualifications, dates, project responsibilities and contact information before deploying.

# MEHAR — THE SERIES

> A cinematic, streaming-inspired personal portfolio built with **HTML, CSS, and vanilla JavaScript**.

The experience presents the portfolio as a series: an opening title screen, episodes for the journey and achievements, project originals, a technical toolkit, and a season-finale contact section.

*This is an independent personal portfolio concept inspired by cinematic streaming-platform storytelling. It is not affiliated with Netflix or any other streaming service.*

---

## ✨ Features

- 🎬 Cinematic opening screen with a **Play Portfolio** interaction
- 📱 Responsive navigation with a mobile menu
- 🖼️ Hero section with an embedded profile photograph
- 📺 **Continue Exploring** cards linking to key sections
- 👩‍💻 **The Pilot** — introduction and education
- 🧭 **My Journey** — timeline-style experience highlights
- 💻 **The Originals** — interactive project cards with detail popups
- 🏆 **The Highlights** — achievements and leadership activities
- 🧰 **The Toolkit** — programming, data science, analytics, web and engineering skills
- ✉️ **Season Finale** — email, LinkedIn, GitHub and phone links
- ♿ Reduced-motion styling and keyboard support for the project dialog

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Layout, responsive styling and animations |
| Vanilla JavaScript | Navigation, project cards and interactions |
| Google Fonts | DM Sans, DM Mono and Manrope |

**No framework, package manager, or build step is required.**

---

## 🚀 Run Locally

1. Download or clone this repository.
2. Open `index.html` in your browser.

Alternatively, start a local server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

## ☁️ Deploy

### Vercel

1. Push the website files to a new GitHub repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Set **Framework Preset** to `Other`.
4. Leave the **Build Command** empty.
5. Set **Output Directory** to `.`.
6. Click **Deploy**.

### Netlify

1. Import the GitHub repository into Netlify, or deploy the website folder manually.
2. Leave the **Build Command** empty.
3. Set the **Publish Directory** to `.`.

### GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder.
4. Save and wait for GitHub Pages to publish the site.

---

## 🖼️ Profile Photograph

The profile photograph is embedded directly inside `index.html` as a Base64 data URL.

**You do not need to upload a separate image file.** The photo will load after deployment as long as the updated `index.html` is committed to the repository.

To replace the photograph in the future, update the embedded image source used by the hero portrait and About section.

---

## ✏️ Customisation

Most website content can be edited directly in `index.html`.

### Update Project Cards

Find the `projects` array near the bottom of the file. Each project includes:

| Property | Description |
|---|---|
| `title` | Project name |
| `tag` | Project category |
| `short` | Short card description |
| `desc` | Detailed popup description |
| `tech` | Technology tags |
| `url` | GitHub or project link |
| `tone` | Project-card background gradient |

Update project descriptions, technologies and URLs whenever your portfolio changes.

### Update Contact Links

Find the contact section and edit the relevant `mailto:`, LinkedIn, GitHub or `tel:` links if your details change.

### Update Academic Details

Search in `index.html` for the hero, About, education and Highlights sections. Keep the CGPA, dates, awards and other details accurate and current.

---

## 📁 Project Structure

```text
mehar-the-series/
├── index.html
└── README.md
```

---

## 📬 Contact

- **Email:** [mehararora47@gmail.com](mailto:mehararora47@gmail.com)
- **GitHub:** [github.com/meharr22](https://github.com/meharr22)
- **LinkedIn:** [linkedin.com/in/mehar-arora-mmmm](https://www.linkedin.com/in/mehar-arora-mmmm/)

---

<p align="center">
  <strong>MEHAR — THE SERIES</strong><br>
  An independent personal portfolio.
</p>

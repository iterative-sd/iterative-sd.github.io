# Towards Active Synthetic Data Generation for Finetuning Language Models

This repository contains the project website for the paper "Towards Active Synthetic Data Generation for Finetuning Language Models".

**Paper:** [arXiv:2512.00884](https://arxiv.org/abs/2512.00884)

## Project Structure

```
├── index.html          # Main website HTML
├── style.css           # Website styling
├── figures/            # Directory for figures (add your figures here)
│   ├── teaser.png      # Main teaser figure
│   ├── method.png      # Method overview figure
│   ├── result1.png     # Result 1 figure
│   ├── result2.png     # Result 2 figure
│   ├── result3.png     # Result 3 figure
│   └── additional.png  # Additional results figure
└── README.md           # This file
```

## Viewing the Website Locally

### Option 1: Using Python (Recommended)

If you have Python installed, you can start a local server:

**Python 3:**
```bash
cd /path/to/iterative-sd-githubio
python -m http.server 8000
```

**Python 2:**
```bash
cd /path/to/iterative-sd-githubio
python -m SimpleHTTPServer 8000
```

Then open your browser and navigate to: `http://localhost:8000`

### Option 2: Using Node.js

If you have Node.js installed:

```bash
# Install http-server globally (one time)
npm install -g http-server

# Run the server
cd /path/to/iterative-sd-githubio
http-server -p 8000
```

Then open your browser and navigate to: `http://localhost:8000`

### Option 3: Using VS Code Live Server Extension

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 4: Direct File Opening

Simply open `index.html` directly in your web browser:
- Double-click the file, or
- Drag and drop into browser, or
- Use `File > Open` in your browser

Note: Some features (like certain JavaScript functionality) may not work when opening files directly.

## Creating the GitHub Pages Website

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" button in the top right corner and select "New repository"
3. Name your repository: `<your-username>.github.io` for a user site, or any name for a project site
   - For this project, you could name it `iterative-sd` or similar
4. Set the repository to **Public**
5. Click "Create repository"

### Step 2: Push Your Code to GitHub

```bash
# Navigate to your project directory
cd /path/to/iterative-sd-githubio

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit: project website"

# Add the remote repository (replace with your repo URL)
git remote add origin https://github.com/<your-username>/<repo-name>.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (gear icon)
3. Scroll down to **Pages** in the left sidebar (under "Code and automation")
4. Under "Source", select **Deploy from a branch**
5. Under "Branch", select **main** and **/ (root)**
6. Click **Save**

### Step 4: Access Your Website

After a few minutes, your website will be available at:
- **User/Organization site:** `https://<your-username>.github.io/`
- **Project site:** `https://<your-username>.github.io/<repo-name>/`

## Adding Your Figures

1. Create a `figures` directory in your project:
   ```bash
   mkdir figures
   ```

2. Add your figure images (PNG, JPG, or SVG format recommended):
   - `teaser.png` - Main overview/teaser figure
   - `method.png` - Method diagram
   - `result1.png`, `result2.png`, `result3.png` - Results figures
   - `additional.png` - Any additional figures

3. Update the image paths in `index.html` if needed

## Customization

### Updating Content

- Edit `index.html` to update text, add new sections, or modify the layout
- Replace placeholder text marked with `[Placeholder: ...]`
- Update author affiliations and links as needed

### Styling Changes

- Edit `style.css` to change colors, fonts, spacing, etc.
- The primary color is `#2962ff` (blue) - search and replace to change the theme color

### Adding New Sections

Copy an existing section block in `index.html` and modify:

```html
<section class="your-section">
    <h2>Your Section Title</h2>
    <div class="figure-container">
        <img src="figures/your-figure.png" alt="Description">
        <p class="caption"><strong>Figure X:</strong> Your caption here.</p>
    </div>
    <p>Your content here.</p>
</section>
```

## Updating the Website

After making changes, push to GitHub:

```bash
git add .
git commit -m "Update website content"
git push
```

GitHub Pages will automatically rebuild and deploy your site within a few minutes.

## Troubleshooting

- **Website not updating?** GitHub Pages can take a few minutes to deploy. Try clearing your browser cache or waiting a bit longer.
- **Images not showing?** Check that file paths are correct and case-sensitive (GitHub is case-sensitive).
- **Custom domain?** You can add a custom domain in the GitHub Pages settings and create a `CNAME` file.

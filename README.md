# Zinoma Management Consultancies — Website

Static website for zinoma-mcs.com.

## File Structure

```
zinoma-mcs.com/
├── index.html       Main site (Home, Services, Expertise, About, Contact)
├── privacy.html     Privacy Policy
├── terms.html       Terms of Use
├── style.css        Shared styles across all pages
├── vercel.json      Vercel deployment config
└── README.md
```

---

## Deploy: Ubuntu Server to GitHub to Vercel

### Step 1: Place files on your server

The files should be at: `/data/websites/zinoma-mcs.com/`

```bash
# If not already there, create the directory and move files
sudo mkdir -p /data/websites/zinoma-mcs.com
cd /data/websites/zinoma-mcs.com
```

### Step 2: Initialise Git

```bash
cd /data/websites/zinoma-mcs.com
git init
git add .
git commit -m "Initial commit: Zinoma website v1"
```

### Step 3: Connect to GitHub

Your GitHub project is named: zinoma-mcs.com

```bash
git remote add origin git@github.com:YOUR_GITHUB_USERNAME/zinoma-mcs.com.git
git branch -M main
git push -u origin main
```

If you need to set up SSH keys on the server first:
```bash
eval "$(ssh-agent -s)"
ssh-add /root/.ssh/id_ed25519
ssh -T git@github.com    # test connection
```

### Step 4: Deploy on Vercel

1. Go to vercel.com and sign in
2. Click "Add New Project"
3. Import your GitHub repo: zinoma-mcs.com
4. Framework preset: Other (static HTML)
5. Root directory: leave as default ./
6. Click Deploy

### Step 5: Add custom domain

In Vercel: Project Settings > Domains

Add:
- zinoma-mcs.com
- www.zinoma-mcs.com

Follow the DNS instructions Vercel provides. Typically:
- A record: @ pointing to 76.76.21.21
- CNAME: www pointing to cname.vercel-dns.com

---

## Updating the site

```bash
cd /data/websites/zinoma-mcs.com
# edit files
git add .
git commit -m "Update: description of change"
git push
# Vercel auto-deploys on every push to main
```

---

## Contact form note

The contact form uses a mailto: link as a no-backend fallback.
It opens the user's email client pre-filled. For a proper server-side
form, options include:

- Formspree (free tier): add action="https://formspree.io/f/YOUR_ID" to the form
- EmailJS: client-side email sending without a server
- Vercel serverless function: add api/contact.js for a POST endpoint

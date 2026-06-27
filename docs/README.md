# zilinxiang.github.io

Personal blog — climate × quantitative finance.

## Deploy to GitHub Pages

1. Create a new GitHub repo named **`<your-username>.github.io`**
   (e.g. `zilinxiang.github.io`)

2. Copy everything in this `blog/` folder into the root of that repo.

3. Push to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "init"
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

4. In the repo Settings → Pages → Source, select **main branch / root**.

5. Your site will be live at `https://<your-username>.github.io` within ~60 seconds.

## File structure

```
index.html          ← home / about / post list
style.css           ← shared styles
posts/
  value-growth-rotation.html
  risk-sentiment-signal.html
  market-making.html
  climate-quant.html
```

## To update a post

Edit the relevant HTML file and push. GitHub Pages auto-deploys on every push.

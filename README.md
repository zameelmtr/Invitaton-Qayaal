# Qayaal – House Warming Invitation

A static invitation website with no build step: plain HTML, images and music.

## Deploy (no coding)
1. Sign in at https://vercel.com (a free account is fine).
2. Click **Add New → Project**, then upload this folder (or push it to GitHub and import the repo).
3. Name the project **qayaal**. Framework preset: **Other**. Leave the build settings empty.
4. Click **Deploy**. Your link will be https://qayaal-invite.vercel.app

## Deploy (Vercel CLI)
    npm i -g vercel
    cd qayaal-invite
    vercel --prod

## WhatsApp link preview
WhatsApp needs the full web address of the preview image. index.html assumes the
site is https://qayaal-invite.vercel.app. If your address is different (e.g. a custom domain),
replace `https://qayaal-invite.vercel.app` in index.html (2 places: og:url and og:image)
and deploy again.

WhatsApp caches previews: test by sending the link to yourself after the final deploy.
To force a fresh preview, add ?v=2 to the end of the link.

## Files
- index.html – the invitation page
- tr.webp, bl.webp, bism.webp, house.webp – decorations cut from the card
- card.jpg – full invitation card
- music.mp3 – background nasheed (starts when the doors open)
- og-image.jpg – WhatsApp/social preview picture
- favicon.png, apple-touch-icon.png – site icons
- vercel.json – caching settings

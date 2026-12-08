KINDLING SITE
Files
  index.html      the whole site (the photo is embedded)
  api/audit.js    the audit form handler (Vercel serverless function)
  hero.mp4        OPTIONAL. Add this file next to index.html and the hero photo is replaced by your video.

Deploy on Vercel (free)
  1. Put this folder in a GitHub repo, or run "npx vercel" inside it.
  2. In Vercel > Settings > Environment Variables add:
       ANTHROPIC_API_KEY, RESEND_API_KEY, OWNER_EMAIL, FROM_EMAIL
  3. Redeploy. The form posts to /api/audit, which emails you a DRAFT audit to review before you send it.

Before launch
  - In index.html find "EDIT THESE BEFORE LAUNCH" near the bottom and set your real email.
  - Send yourself a test submission. The function has not been tested with live keys.
  - The site says audits are "reviewed by Kindling". Keep that true: read each draft before it goes out.

Hero video (real footage)
  - Use a short clip, 8 to 15 seconds, no audio, ideally slow motion with kids and families in warm light.
  - Free libraries: Pexels Videos, Pixabay Videos, Mixkit (mixkit.co/free-stock-video/baseball/).
    Check each clip's license before using it commercially.
  - If you film a real local team yourself, get written permission from parents or guardians first.
  - Nostalgic grade (warm, soft motion blur, grain, small file). Needs ffmpeg installed:
      ffmpeg -i clip.mp4 -an -t 12 -vf "scale=960:-2,tmix=frames=3,eq=saturation=1.15:contrast=1.05,colorbalance=rs=.08:bs=-.1,noise=alls=14:allf=t,vignette" -c:v libx264 -crf 25 -preset slow -movflags +faststart hero.mp4
    The page also adds grain, flicker and soft edges on top, so a plain clip works too.

Hosting client websites
  - Hosted sites go on a subdomain of your own domain (for example, clientname.yourdomain.com).
    Cloudflare Pages or Netlify free tiers handle this at no cost.
  - Terms on the site: Ignite 30 days, Kindle 3 months, Blaze 12 months, Hearth while subscribed.
    When the period ends, send the client the files or move them to a higher plan.
  - A custom domain name (about $12 a year) is bought by the client and you connect it.


FORM SUBMISSIONS TO YOUR EMAIL (no server needed)
The form sends each request to your personal inbox through FormSubmit. Your address is stored encoded in the page, never displayed.
1. Publish the site, then submit the form once yourself.
2. FormSubmit emails you an activation link. Click it. Requests then arrive as emails.
3. Optional, more private: in that email FormSubmit gives a random alias. Paste it into CONFIG.formId in index.html and the address is not in the page at all.
Check spam the first time. The api/audit.js function is now optional and not used by the form.


MORE RELIABLE EMAIL SETUP (recommended): Web3Forms
1. Go to web3forms.com, enter your email, and they email you a free access key. Nothing to activate per form.
2. Open index.html, find CONFIG near the bottom, and paste the key between the quotes of accessKey.
3. Re-upload index.html. Submissions now arrive in your inbox. The key is safe to be public and your address never appears on the page.
Tip: add #debug to the end of your site address before submitting to see the exact reason if a send fails.

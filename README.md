NexIdentity
One QR for your contacts, social links, business details, UPI payment QR and emergency info.
A single file website (`index.html`). No app, no signup, no server for the text details.
What is in this repository
`index.html` : the whole website (design, animations, QR maker). This is the only file you need.
`README.md` : this guide.
How it works
A person fills the form. Every field is optional.
The details are packed into the link itself (after the `#`). The QR code contains that link.
When someone scans it, the page unpacks the link and shows the animated profile.
Photo and UPI QR images are the only things stored online (Supabase Storage). The link only holds a short file name.
Because details live in the link, anyone with the QR or link can see them. Add only what you are happy to share.
Deploy free on GitHub Pages
Create a free GitHub account and a Public repository named `cards`.
Upload `index.html` (Add file > Upload files) and commit.
Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
Your site: `https://YOUR-USERNAME.github.io/cards/`
To update: upload the new `index.html` the same way. It replaces the old one.
Change the brand name
Open `index.html` on GitHub (pencil icon). Find `const BRAND='NexIdentity';`, change the name, commit.
Turn on photo and UPI QR upload (Supabase, free)
Photo upload works only after this setup. Without it, the site still works and shows a note.
Sign up at supabase.com and create a new project (free plan).
Open SQL Editor, paste this, and run it:
```sql
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('nex', 'nex', true, 307200, array['image/jpeg'])
on conflict (id) do nothing;

create policy "nex anon upload" on storage.objects
for insert to anon with check (bucket_id = 'nex');
```
Open Project Settings > API. Copy the Project URL and the publishable key (starts with `sb_publishable_`). Never use the secret or service_role key.
In `index.html` find the line `const SUPA={url:'',key:'',bucket:'nex'};` and fill it:
```js
const SUPA={url:'https://abcdxyz.supabase.co',key:'sb_publishable_xxxxx',bucket:'nex'};
```
Commit. Reload the site: the form now shows Photo & payment QR.
Limits to know
Free plan: 1 GB file storage. Images are shrunk before upload (photo about 40 to 80 KB), so roughly 10,000 or more photos fit.
Free Supabase projects pause after 1 week of inactivity. While paused, photos do not load. Open the Supabase dashboard once a week, or upgrade when you have paying customers.
Uploaded images have public web addresses. Anyone who has a card link can open them.
Anyone who finds your site can upload images up to the bucket limit (300 KB, JPEG). Watch your storage in the Supabase dashboard.
Printing the QR (phone cases, stickers)
Print at least 3 cm wide, black on white, with a clear white border.
Scan the printed result with two different phones before ordering in bulk.
Put the QR on the outside of a case. A cover over the QR blocks scanning.
Privacy
Details are in the link, not on a server. Photos and UPI QR images are in Supabase.
If you sell this to the public, add a privacy policy and get consent from anyone whose details you enter. India's DPDP Act applies to personal data. Check current rules.
Known limits
Editing creates a new link and QR. Old QR codes keep the old details.
Very long text may not fit in one QR. The site will tell you to shorten it.

# Alex Chelaru, private chef, Gran Canaria

The website. Plain HTML, CSS and JavaScript. No framework, no build step, no
dependencies, nothing to install and nothing that can go out of date.

```
index.html      the whole page
styles.css      the design system and every style
app.js          sticky nav, hero parallax, enquiry form
img/            all photography, already graded and compressed
favicon.svg     browser tab icon
_headers        caching and security headers (Cloudflare Pages reads this)
robots.txt      search engine rules
sitemap.xml     search engine index
```

Total weight is about 1.5 MB, most of it photography. The page loads in one
round trip and works with JavaScript switched off, apart from the form.

---

## The domain is already set

Every file is already pointed at **alexchelaru.com** — the canonical link, the
Open Graph and Twitter tags, the JSON-LD business record, `robots.txt` and
`sitemap.xml`. Nothing to edit before launching.

If the domain ever changes, these are the only places it appears:

```bash
grep -rn 'alexchelaru\.com' index.html robots.txt sitemap.xml
```

---

## Step 1. Put the code on GitHub

Create a new **empty** repository at <https://github.com/new>. Name it
`chelaru-chef`. Do not tick "Add a README", the folder already has one.

Then, from inside this folder in Terminal:

```bash
git init
git add -A
git commit -m "The website"
git branch -M main
git remote add origin https://github.com/alexpetruchelaru-sketch/chelaru-chef.git
git push -u origin main
```

If GitHub asks for a password, it wants a personal access token, not your
account password. Easiest route is to install GitHub Desktop and drag the folder
in instead.

---

## Step 2. Connect Cloudflare Pages

1. Cloudflare dashboard, then **Workers & Pages**, then **Create**, then the
   **Pages** tab, then **Connect to Git**.
2. Authorise GitHub and pick `chelaru-chef`.
3. On the build settings screen:
   - Framework preset: **None**
   - Build command: **leave completely empty**
   - Build output directory: **`/`**
4. **Save and Deploy.**

It finishes in under a minute and gives you a `chelaru-chef.pages.dev` address.
Check the site there before pointing your domain at it.

---

## Step 3. Point your domain at it

In the Pages project, open **Custom domains**, then **Set up a custom domain**,
and enter `alexchelaru.com`. Because the domain is registered at Cloudflare, it
adds the DNS record itself and issues the TLS certificate automatically. It is
usually live in two or three minutes.

Then repeat for `www.alexchelaru.com`, so both spellings work.

To make `www` redirect to the bare domain rather than serving the site twice
(which search engines treat as duplicate content), add one redirect rule:
**Rules**, then **Redirect Rules**, then **Create rule**.

- If: Hostname **equals** `www.alexchelaru.com`
- Then: **Dynamic** redirect to `concat("https://alexchelaru.com", http.request.uri.path)`
- Status **301**, and tick **Preserve query string**

---

## Making changes later

Edit the files, then:

```bash
git add -A
git commit -m "what changed"
git push
```

Cloudflare rebuilds and republishes automatically, usually within a minute.
There is no build to break.

### The things you are most likely to want to change

| What | Where |
| --- | --- |
| Prices | `index.html`, search for `menu-price` and for the table under "Practical" |
| A dish, or its description | `index.html`, inside the matching `<article class="menu">` |
| Email or phone number | `index.html` (search for the address) and the top of `app.js` |
| Colours | `styles.css`, the `:root` block at the very top |
| A photograph | drop a new file into `img/` and point the `src` at it |

---

## Photography

Every photograph on the site is Alex's own work, graded warm and low contrast
with slightly lifted blacks, then resized and converted to WebP. Nothing is a
stock image and nothing is AI generated.

Two gaps to close when the photographs from the first two catered dinners come
back:

1. **A portrait.** There is no photograph of Alex on the site because there
   isn't a usable one yet. The chef section is built to read well without one,
   but a portrait that is not in chef's whites would strengthen it.
2. **A villa hero.** The hero is currently a real table Alex laid and cooked,
   shot from above. A wide photograph of a laid terrace table at golden hour,
   with guests, would be a stronger opening image. Drop it in as
   `img/hero-table.webp` at roughly 2400px wide and nothing else needs changing.

---

## The enquiry form

The form validates in the browser, then opens the visitor's email app with every
field already written into the message. There is no server and no database,
which means nothing to maintain, nothing to be breached, and no monthly cost.

The WhatsApp link beneath it carries the same details, so a visitor on a phone
can send the enquiry without an email app configured.

If you later want enquiries to arrive without the visitor's email app opening,
the smallest change is a [Cloudflare Worker](https://developers.cloudflare.com/workers/)
or a free form service such as Formspree. Worth doing only once the volume
justifies it.

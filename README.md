# Mariyam Bin Ayan — Portfolio

Single-page portfolio (HTML/CSS/JS, no build step). Works on GitHub Pages.

## Setup
1. Add your photos to this folder as `Ayan1.jpg` (hero portrait, 4:5 ratio) and `Ayan2.jpg` (About section, square).
   Until then, an "MA" placeholder shows.
2. Open `index.html` and edit the `CONFIG` block at the top of the `<script>`:
   - `links` — live URLs for SafeCore, Bachelor Hub, the Tech Nexa work tool, diginetcom.net and technexaca.com. Leave one as `""` to hide its button. The "Live products & sites" stat counts the non-empty ones automatically.
   - `social` — add, remove or change links.
3. CVs live in `cv/`. Replace the PDFs with new versions using the same file names.

## Role-specific links for recruiters
- Tech Support / NOC view: `https://ayan3279.github.io/Portfolio/?role=support`
- Data Analyst view: `https://ayan3279.github.io/Portfolio/?role=data`

## Interactive stats
The four numbers under the hero are clickable cards. Experience shows a timeline, Companies and Publications jump to the matching section, and Live products lists every live link. Publication and live-product counts update automatically from the data in the script.

## Contact form (direct messages to your inbox)
1. Go to https://web3forms.com and type your email (mariyambinayan@gmail.com). No account needed.
2. They email you an Access Key. Open that email and copy the key.
3. In `index.html`, find `formKey: ""` near the top of the script and paste the key between the quotes.
4. Upload `index.html` to GitHub. Test the form once. Messages now arrive in your inbox.

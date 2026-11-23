# UniSmart Admits: short links for the counselling form

Short, clean links that show a red "Free Counselling Call" preview card in DMs and chats,
then open the enquiry form with the right source in the Enquiry Log.

| Link | Opens | Source in Enquiry Log |
|---|---|---|
| https://unismartadmits.github.io/call/ig/ | enquiry form | insta-comment (Instagram comment auto-DMs) |
| https://unismartadmits.github.io/call/fb/ | enquiry form | fb-comment (Facebook comment auto-DMs) |
| https://unismartadmits.github.io/call/ | enquiry form | call |

## Add a new short link
Copy the `ig` folder, rename it (e.g. `yt`), and in its `index.html` change `src=insta-comment`
(2 places) and the `og:url` line. Commit; it is live in about a minute.

## Files
- `og.png`: the 1200x630 preview image (logo + "Free Counselling Call").
- `*/index.html`: preview tags for WhatsApp/Instagram/Facebook, then forwards to the form.

Hosted with GitHub Pages: Settings > Pages > Deploy from a branch > `main` / root.

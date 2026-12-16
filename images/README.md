# Brios image assets

Generated with the built-in image_gen tool on 2026-10-28, then optimized to WebP. The supplied logo is preserved as brios-logo.jpg, with a resized application icon at src/app/icon.png.

- hero.webp: golden retriever and gray tabby together in a warm, sunlit home.
- team.webp: clearly illustrated two-person veterinary team caring for a dog and cat; not real staff.
- food.webp: unbranded ceramic kibble bowls and a kraft pouch.
- patient-1.webp through patient-12.webp: twelve distinct generated dog/cat portraits for the sample gallery; not real patients.
- portrait-dog.webp and portrait-cat-solid-ears.webp: transparent violet dog and yellow cat silhouettes decorating the team portrait, independently positioned around the photo frame. The cat has opaque golden ear interiors.
- portrait-dog-raised-tail-bark.webp and portrait-cat-yawn.webp: registered alternate expressions for the portrait hover, edited with built-in image_gen. The dog's raised tail is drawn directly in its alternate image. Prompts are recorded in scripts/assets-manifest.json.
- The normal cat's inner ears are filled to match the yawn. The barking dog's tail is drawn in a different static pose; no tail cutout or wag animation is used. The portrait hover triggers both expression swaps and a short CSS bark-line effect.

Full generation prompts and original local output paths are recorded in scripts/assets-manifest.json. scripts/prepare-assets.mjs performs the WebP optimization when those source PNGs are available. The committed WebP files are sufficient to run and build the website on any checkout.

The favicon uses brios-logo-transparent.png, edited with built-in image_gen to remove only the white background while preserving the supplied purple/yellow logo and lettering. The source is retained here and resized to src/app/icon.png with its alpha channel preserved. The original images.jpg and brios-logo.jpg remain available.

Replace sample imagery with approved originals before publication. No assumed food-brand logos or invented staff photographs were created.

- team-member-1.webp and team-member-2.webp: 600×750 crops of team.webp (one professional each, with the dog and the cat respectively) for the per-member team portraits. Same sample illustration, not real staff.

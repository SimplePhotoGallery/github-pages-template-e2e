# Photo gallery on GitHub Pages

This is a repository template. It keeps your photos in Git and uses GitHub Actions to build a [Simple Photo Gallery](https://github.com/SimplePhotoGallery/core) site and publish it on GitHub Pages. Add photos, push, and the gallery updates.

```
.
├── .github/workflows/deploy-gallery.yml   # Builds and deploys the gallery
├── .gitignore                             # Ignores generated thumbnails and HTML
└── photos/
    ├── gallery/gallery.json               # Title, description, sections and captions
    ├── sample-01.webp                     # Sample photos; replace them with your own
    ├── sample-02.webp
    └── sample-03.webp
```

## Set up your repository

1. Open the [template repository](https://github.com/SimplePhotoGallery/github-pages-template), click **Use this template → Create a new repository**, pick a name and create the repository. Public repositories can use GitHub Pages on every plan; private ones need a paid plan. With the [GitHub CLI](https://cli.github.com/) you can run this instead:

   ```bash
   gh repo create my-gallery --template SimplePhotoGallery/github-pages-template --public --clone
   ```

2. In your new repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Open the **Actions** tab, select **Deploy gallery to GitHub Pages** and click **Run workflow**, or push a change to `photos/`. The finished run links to the published site.

Until step 2 is done, pushes still start the workflow, but it only checks the Pages setting and stops with a "Gallery not deployed" warning. Running the workflow by hand fails with the same message, so you know what to fix.

## Add photos

Put photos and videos in the `photos/` folder, commit and push to `main`. Each build:

- appends new files to the last section of the gallery,
- removes entries for files you deleted (`--prune`),
- creates thumbnails, the social media card and the HTML page.

Delete the sample photos when you add your own. The header image is set by `headerImage` in `photos/gallery/gallery.json`, so point it at one of your photos.

Videos need FFmpeg. The workflow installs it automatically when `photos/` contains video files.

## Edit the title, sections and captions

`photos/gallery/gallery.json` is the gallery configuration. Edit it on GitHub or locally and push. Your changes are kept, because the build only adds new photos and removes deleted ones. See the [configuration guide](https://github.com/SimplePhotoGallery/core/blob/main/docs/configuration.md) for all options.

To place a photo in a specific section, add an entry for it to that section's `images` array. The size fields can stay `0`; the build fills them in:

```json
{ "type": "image", "filename": "my-photo.jpg", "width": 0, "height": 0 }
```

By default the workflow does not write to your repository, so photos found during a build appear on the site but not in your `gallery.json`. To commit the updated `gallery.json` after each build, add the repository variable `SPG_COMMIT_GALLERY_JSON` with the value `true` (**Settings → Secrets and variables → Actions → Variables**). The bot commit is marked `[skip ci]`, and pushes made with the workflow token never start another run. Pull before editing locally so you have the latest file. If someone pushes to `main` while a build runs, the commit step fails and the next build tries again.

To preview locally, install Node.js 22 or newer and run:

```bash
npx simple-photo-gallery@2 build --gallery photos
npx --yes serve photos
```

Open the address that `serve` prints. The generated files are ignored by Git.

## Site URL and custom domains

The workflow sets `url` in `gallery.json` from the GitHub Pages address, for example `https://<you>.github.io/<your-repo>/`. Social media cards and canonical links use it. Set `url` yourself to use another address. The workflow never overwrites a `url` that is already set.

For a custom domain, configure it under **Settings → Pages → Custom domain**. GitHub Pages then reports that domain as the site address. If `url` was already filled in, update it in `gallery.json`.

The gallery uses relative links, so it works both on a project site (`https://<you>.github.io/<your-repo>/`) and at the root of a user site or custom domain.

## Limits and large libraries

GitHub Pages sites can be at most 1 GB and GitHub rejects files larger than 100 MB. Repositories should stay well under a few gigabytes. Photos are published as they are, so resize very large originals before adding them.

[Git LFS](https://git-lfs.com/) keeps large files out of the Git history. The workflow checks out LFS files, but LFS storage and bandwidth count against your GitHub quota, and the published site is still limited to 1 GB.

For bigger libraries, store the photos on a service such as Cloudflare R2 or Amazon S3 and build the gallery with `--base-url` so it links to them. See the [deployment guide](https://github.com/SimplePhotoGallery/core/blob/main/docs/deployment.md).

## Customize the workflow

- `PHOTOS_DIR` in the workflow sets the photo folder. Also update the `photos/**` path filter under `on.push` when you change it.
- `SPG` pins the CLI to major version 2. Change it to try a newer major version.
- For albums in subfolders, add `--recursive` to both the `init` and `build` commands and create the sub-galleries locally once with `npx simple-photo-gallery@2 init --photos photos --recursive`. See the [`init` command](https://github.com/SimplePhotoGallery/core/blob/main/docs/commands/init.md).
- Drop `--prune` if gallery entries should stay after their files are deleted.

## Get help

This template is maintained alongside [Simple Photo Gallery](https://github.com/SimplePhotoGallery/core). Report problems and ask questions in the [core repository's issues](https://github.com/SimplePhotoGallery/core/issues).

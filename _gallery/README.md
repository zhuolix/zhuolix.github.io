# Gallery Images

Put photo files in this directory (`_gallery/`).
Jekyll copies them to the site under `/gallery/`.
For example, `_gallery/photo.JPG` is served at `/gallery/photo.JPG`,
and `_gallery/images/photo.JPG` is served at `/gallery/images/photo.JPG`.

Then add one entry per photo to `_data/gallery.yml`, in display order:

```yaml
gallery_items:
  - image_path: /gallery/photo.JPG
    title: "Short caption"
    alt: "Description of the photo for screen readers"
```

Keep the letter case in `image_path` exactly as in the file name.
The gallery page shows only the photos listed in `_data/gallery.yml`.

picdir
======

A simple web service that allows you to upload an image and then link to a
dynamically-resized version of it.

It's a useful tool for self-hosted blogs and documentation.

## Configuration

Environment variables (read in `lib.php`; under php-fpm, set them in the
pool with `env[NAME] = value`, since php-fpm clears the environment):

| Variable | Default | Meaning |
|---|---|---|
| `PICDIR_UPLOAD_DIR` | `uploads` | where uploads are saved |
| `PICDIR_RESIZED_DIR` | `resized` | where resized images are cached; resize.php also makes its temp files here |
| `PICDIR_PASSWORD_FILE` | `password` | the upload password's hash (see below) |

- `PICDIR_UPLOAD_DIR` and `PICDIR_RESIZED_DIR` are **relative paths**:
  they're also URL paths (`resize` redirects to `resized/...`), so the web
  server must serve both dirs at those paths, next to the code.  Both must
  be writable by PHP.  The code itself can be read-only.
- `resized/` is a cache: it can be deleted, and is recomputed from
  `uploads/`.  Only `uploads/` and the password file need backing up.
- If the password file exists, it should contain a password hashed with
  PHP's `password_hash()` (`./run.sh hash-password PASS FILE`).  The app
  will require that password to upload a picture.  Keep it outside the
  served dirs: `PICDIR_PASSWORD_FILE` can point anywhere.
- The upload size limit is PHP's: `upload_max_filesize` and
  `post_max_size` (and the web server's request body limit, if it has
  one).
- Needs PHP's GD and EXIF extensions (Debian: `php-gd`; EXIF is in
  `php-common`).
- Because of the way `router.php` and `.htaccess` work, under Apache it
  should be hosted at `https://www.example.com/picdir/`.  `router.php` also
  works at `/`, if the web server sends paths without a file to it (Caddy:
  `php_fastcgi` with `try_files {path} {path}/index.php router.php`).

## Files

- `router.php`: Used to get rid of `.php` extensions.  Passed to the PHP dev
  server, AND runs in production via `.htaccess`.
- `index.php`: The home page.
- `upload.php`: Upload an image and store it with a unique filename.
- `resize.php`: Request a resized version of an image.  Computes it, and then
  redirects to a static file.

## Data

- `uploads/`: Where user data is stored.
- `resized/`: Where resized images are cached.

## Ideas

- `fetch.php`: Fetch image with curl?
- `all.php`: List all images, instead of just recent ones.
- Configure Dreamhost send mails from picdir@oilshell.org to this script too?
  - Will it respond with a URL?
  - Or maybe you can view "recently mailed"?
  - Or use a free tier of an API?
- Support multiple uploads on a page, or many in an e-mail?

## Links

- JavaScript drag and drop.  This would be nice but looks complex, a lot of
  code:
  - <https://www.smashingmagazine.com/2018/01/drag-drop-file-uploader-vanilla-js/>
- [CImage and img.php](https://cimage.se/): *server-side resize, crop and
  processing of images using PHP GD*.
- Comment on picdir: <https://lobste.rs/s/nmvcdk/why_bloat_is_still_software_s_biggest#c_c1t7ho>


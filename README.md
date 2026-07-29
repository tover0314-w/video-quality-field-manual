# Video Quality Field Manual

An open, evidence-first technical reference for diagnosing compression artifacts, scaling softness, blur, noise, timing errors, and delivery-only video degradation.

The manual is maintained by PixelatedFix. Its method deliberately prioritizes clean-source recovery, correct exports, and delivery checks before enhancement. Product involvement and technical limits are disclosed on the site.

## Publishing model

This repository contains plain static files served by GitHub Pages from the root of the `main` branch. It uses no GitHub Actions or other CI workflow.

## Local preview

Any static file server will work. For example:

```bash
ruby -run -e httpd . -p 8000
```

## License

Original prose and site code are available under the MIT License. Video tools and commands are used at your own risk; work on copies and preserve original media.

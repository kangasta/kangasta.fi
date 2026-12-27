# kangasta.fi

[![Deploy](https://github.com/kangasta/kangasta.fi/actions/workflows/deploy.yml/badge.svg)](https://github.com/kangasta/kangasta.fi/actions/workflows/deploy.yml)

My personal website: [kangasta.fi](https://kangasta.fi).

The site is generated from [site.yaml](./site.yaml) with [piacere](https://github.com/kangasta/piacere). To preview it locally:

```sh
pip install -r requirements.txt
piacere dev site.yaml
```

To build the site and its link preview image into `public/`, run `piacere build site.yaml`. This requires Chrome or Edge, or a browser installed with `playwright install chromium`.

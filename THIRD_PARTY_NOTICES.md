# Third-party notices

Lookout is released under the license in [LICENSE](LICENSE). Its Docker image also contains the open-source software below, which keeps its own license. The image is based on the official `python:3.12-slim` (Debian) image, whose packages carry their own licenses.

## Python packages

| Component | License | Project |
|---|---|---|
| Docker SDK for Python | Apache-2.0 | <https://github.com/docker/docker-py> |
| Requests | Apache-2.0 | <https://github.com/psf/requests> |
| PyYAML | MIT | <https://github.com/yaml/pyyaml> |
| Flask | BSD-3-Clause | <https://github.com/pallets/flask> |
| Waitress | ZPL-2.1 | <https://github.com/Pylons/waitress> |

Each component is the property of its authors and is distributed under its own license. Full license texts come with each package (in `site-packages`, `node_modules` or the image's `/usr/share/licenses` and `/usr/share/doc` folders) and are available from each project's website. If you notice a missing or wrong entry, please open an issue.

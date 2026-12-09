# Script for downloading YouTube videos

## Setup

See the SETUP.md file for setup instructions.

## Usage

Create a copy of the `user_config_template.ini` and rename it to `user_config.ini`. Change `channel_url` and `download_directory` to match your requirements.

## Troubleshooting

Sometimes it works to use cookies from the browser and other times it only works without cookies. 🙄
Fiddle with commenting/uncommenting the `cookiesfrombrowser` line in `src/main.py`.

### TODO

* Use a `pyproject.toml` instead of the brittle `requirements.txt`
* Move the `cookiesfrombrowser` to the config file.
* Add UI

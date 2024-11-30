## Setup

This project uses Python 3.12, which can be downloaded from [here](https://www.python.org/downloads/).

**Note!** The below instructions assume your Python installation can be found under `PATH`. \
If it is not, open a command prompt and use this before following the instructions below (if the location of your Python install is different, you will need to change the paths):

```bat
set PATH=C:\Program Files\Python312;C:\Program Files\Python312\Scripts;%PATH%
```

Afterwards, run the script and/or commands using this command prompt window. If you close it, you will need to enter the above command again.

You can use the following command to view what version of Python you have:

```bat
python -V
```

### Option 1 (Automatic):

1. Run the `setup.bat`
2. Verify there are no errors
3. Replace the value of `DISCORD_BOT_TOKEN` in `.env` with a valid bot token

Note: The script will not clear an existing `.venv`. If a `.env` file already exists, it will attempt to rename it to `.env.bak`. If that file already exists, you will be prompted to overwrite it. Choosing no will not stop it from overwriting the `.env` file.

### Option 2 (Manual):

(The below commands assume you are running them from the repository's root directory. If you are not, change the paths to lead to the directory.)

1. Create a virtual environment
	
	```bat
	python -m venv .venv
	```
  
2. Activate the virtual environment

	```bat
	.venv\Scripts\activate.bat
	```
 
3. Install the required packages
	
 	```bat
	pip install -r requirements.txt
	```
 
	**OR**
   
	```bat
	pip install [package from the requirements list below]==[required version]
	```

4. Create a `.env` file containing the following:
	- `FRACTALTHORNS_USER_AGENT`: The user agent to display when making requests (e.g.: `"Fractal-RHOMB"`). You can add, for example, `{VERSION_SHORT}` to it in order to include the current version.
	- `DISCORD_BOT_TOKEN`: The bot token to use (should look something like: `"MTI3NDQ1MzU3ODgxNTI0NjQ1Ng.GunicA.M8NJF5U5rO67b88NA4FioSL5IR-5Dd80ntuuyI"`).
	- `BOT_ADMIN_USERS`: User IDs that are allowed perform administrative bot actions (you'll probably want to add your own here) (e.g.: `["643945264868098049", "1094517382782926858"]`)

### Optional
- You can add `NXEYE_EMOJI`, `NSIRP_EMOJI`, and `LOOK2_EMOJI` to the environment variables to make the bot use emojis. You can add emojis to a bot from `https://discord.com/developers/applications/<app id>/emojis`. Expected values are one or more emojis, obtained from the "copy markdown" button on that page (though it could also just be text). To keep the formatting consistent, `NSIRP_EMOJI` should include a `> ` at the start.
- You can add an `aetol` directory to the root, along with `particle_dictionary.tsv`, `word_dictionary.tsv`, and `idiom_dictionary.tsv` inside of it in order to enable access to the Aetol commands. Particles should have the format: `name`, `meaning`, `as verb`, `as noun`, `notes`, `category`; words should have the format: `name`, `meaning`, `as verb`, `as noun`, `formation`, `category`; and idioms should have the format: `name`, `meaning`. Including these as a header is also required.

## Requirements

- [Aiofiles (24.1.0)](https://pypi.org/project/aiofiles/24.1.0/)
- [Aiohttp (3.11.8)](https://pypi.org/project/aiohttp/3.11.8/)
- [Aiohttp-sse-client2 (0.3.0)](https://pypi.org/project/aiohttp-sse-client2/0.3.0/)
- [Pillow (10.4.0)](https://pypi.org/project/pillow/10.4.0/)
- [Py-cord (2.6.1)](https://pypi.org/project/py-cord/2.6.1/)
- [Python-dotenv (1.0.1)](https://pypi.org/project/python-dotenv/1.0.1/)
- [RapidFuzz (3.10.1)](https://pypi.org/project/RapidFuzz/3.10.1/)
- [Visaul C++ 2019](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)

	_(and any dependencies for the above)_

Newer versions may be used as long as they are backward compatible. Older versions may have incorrect behaviour or break entirely.
# rewards-farmer

Desktop automation for [Microsoft Rewards](https://rewards.bing.com/) using Microsoft Edge and Selenium.

## Credits and original source

This project is a modified copy of:

- Repository: [User0332/rewards-farmer](https://github.com/User0332/rewards-farmer)
- Author: [User0332 (Carl Furtado)](https://github.com/User0332)
- Original license: MIT (see `LICENSE`)
- Approach documented in: [https://youtu.be/4qdPcMNaioA](https://youtu.be/4qdPcMNaioA)

Almost all of the browser automation, Edge profile handling, human-like mouse paths, typing delays, tab helpers, and Rewards selectors come from that original repo.

This fork only changes how search queries and the visual-search image are produced:

- Removed the Ollama / `gemma4:cloud` LLM dependency
- Generate Bing queries in plain Python from `nouns.txt` and templates
- Do not append `-noai` to search queries
- Download a random TheBurntPeanut / roasted-peanut image for the visual search task

If you use or publish this code, keep the original MIT license and credit User0332 / [github.com/User0332/rewards-farmer](https://github.com/User0332/rewards-farmer).

## Warning

**Use at your own risk.**

Microsoft Rewards terms do not allow automated collection of points. Accounts can be locked, points can be wiped, and Microsoft can take further action. This project is for local experimentation only. Do not run it against an account you care about.

The original video covers some of the anti-detection ideas used here (human-like mouse paths, typed key intervals, a dedicated Edge profile). None of that is a guarantee you will not be detected.

## What it does

On each run it tries to:

1. Complete the Daily Set cards
2. Complete Explore on Bing cards (when that section exists in your market)
3. Complete Visual Search by uploading an image
4. Click remaining earn cards that still have points
5. Run enough Bing searches to fill the daily search bar
6. Claim bonus points on the dashboard if the button is present

Searches are typed into Bing with no `-noai` suffix.

## Requirements

| Need | Notes |
| --- | --- |
| Python 3.12+ | 3.14 works. The original repo asked for Poetry; pip is enough. |
| Microsoft Edge | Desktop browser. |
| Edge WebDriver | Version should match Edge. If Edge is already installed you usually already have it. |
| Windows, macOS, or Linux | Written around Edge on desktop. |
| Internet | Needed for Rewards pages and for the first visual-search image download. |

Python packages:

    selenium>=4.46.0,<5.0.0
    numpy>=2.0.0,<3.0.0

No Ollama, no API keys, no cloud model.

## Install

    git clone <your-fork-url> rewards-farmer
    cd rewards-farmer
    python -m venv .venv

Windows:

    .venv\Scripts\activate
    pip install -r requirements.txt

macOS / Linux:

    source .venv/bin/activate
    pip install -r requirements.txt

Poetry still works if you prefer it:

    poetry install

## First-run login

The script uses a dedicated Edge user-data directory (`./data-dir`) so it does not touch your normal browsing profile.

1. From the **project root** run `python src/main.py`
2. When Edge opens, press `Ctrl+C` in the terminal.
3. In that same Edge window, sign in to your Microsoft account on:
   - https://www.bing.com/
   - https://rewards.bing.com/
4. EU / UK users: accept the consent banner once on both sites. The choice is stored on the profile.
5. Close every Edge / EdgeDriver window.
6. Run `python src/main.py` again. Automation should start.

If Edge signs into the wrong profile, create a new profile inside the driven window and set `PROFILE_NAME` in `src/constants.py` (for example `Profile 1`). Default is `Default`.

Always launch `src/main.py` from the project root so `nouns.txt` and `visual_search.jpg` resolve correctly.

## Configuration

| File / constant | Purpose |
| --- | --- |
| `src/constants.py` → `USER_DATA_DIR` | Edge profile folder. Default `./data-dir`. |
| `src/constants.py` → `PROFILE_NAME` | Edge profile name inside that folder. |
| `nouns.txt` | One seed word per line. Used to build daily search queries. |
| `src/rewards_tasks.py` → `VISUAL_SEARCH_IMAGE_PATH` | Where the downloaded visual-search image is saved. Default `visual_search.jpg` in the project root. |
| `src/visual_image.py` → `DIRECT_URLS` | Direct image URLs tried first (TheBurntPeanut posts / avatar, plus peanut photos). |

You do not need to place an image by hand. On visual search the script:

1. Shuffles TheBurntPeanut / peanut image URLs
2. Tries Wikimedia Commons as extra candidates
3. Downloads the first file that actually comes back
4. Saves it as `visual_search.jpg`
5. Uploads that file to Bing visual search

If every download fails and a previous `visual_search.jpg` exists, that file is reused.

## Search query generation

`src/llm_utils.py` no longer talks to a model.

- Daily searches: pick a random noun, then emit short queries such as `best garden`, `latest music news`, `how does computer work`.
- Explore-on-Bing cards: map common card text (weather, stocks, lyrics, travel, etc.) to fixed queries; otherwise strip instruction words and keep a few keywords.

Queries are printed as `[SEARCH] ...` so you can see what was typed.

Edit `nouns.txt` to change the flavor of the search grind. Keep one word per line, three or more letters.

## Project layout

    .
    ├── nouns.txt                 # search seed words
    ├── requirements.txt
    ├── pyproject.toml
    ├── visual_search.jpg         # created on first successful image download
    ├── data-dir/                 # Edge profile (created at runtime, gitignored)
    └── src/
        ├── main.py               # entry point
        ├── rewards_tasks.py      # task flow
        ├── llm_utils.py          # plain-Python query generator
        ├── visual_image.py       # random peanut image download
        ├── element_selectors.py  # Rewards / Bing locators
        ├── mouse_trajectory.py   # Fitts / bezier pointer motion
        ├── mimic_typing.py       # inter-key delays
        ├── tab_utils.py          # tab focus / cleanup
        └── constants.py

Helper scripts in `src/` (`check_selectors.py`, trajectory visualizers, keypress tools) are from the original repo. They are optional and not required to farm tasks.

## How a run works

`src/main.py` starts Edge with automation flags stripped and the isolated profile loaded, then calls `RewardsTaskUtils.complete_all_tasks()`.

Mouse movement uses a distorted cubic bezier plus Fitts-law timing. Typing uses three delay buckets so keystrokes are not a flat interval. Extra tabs opened by Rewards cards are closed after each task.

Rewards markup changes often and differs by market. Selectors are mostly text / id based rather than brittle absolute XPaths. If a section is missing (Explore on Bing is absent in some en-US layouts), that step is skipped or warned instead of always hard-crashing, but UI changes can still break a run. Check the terminal output.

## Troubleshooting

**Edge opens, then nothing happens / wrong account**

You are on the global profile. Use a dedicated `PROFILE_NAME` and complete the first-run login steps above.

**MoveTargetOutOfBoundsException or click failures**

The window is too small or an element is off-screen. Maximize Edge. The mouse helper already tries to scroll the target into view.

**Visual search fails**

Confirm `visual_search.jpg` exists after the download log line. Corporate networks sometimes block `pbs.twimg.com` or Wikimedia. Drop any `.jpg` / `.png` onto `visual_search.jpg` yourself if needed.

**Searches run but points do not move**

You must be signed in on both Bing and rewards.bing.com in the same profile. Some markets cap desktop search points earlier than others.

**no Explore on Bing section**

Normal for some regions. Daily searches and the other cards can still complete.

**WebDriver version mismatch**

Update Edge and install the matching [Edge WebDriver](https://learn.microsoft.com/en-us/microsoft-edge/webdriver/).

## License

MIT, same as the original [User0332/rewards-farmer](https://github.com/User0332/rewards-farmer) project. See `LICENSE`.

This README does not grant permission to violate Microsoft's terms. You are responsible for how you use the code.

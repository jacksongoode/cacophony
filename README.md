# cacophony

What do you watch when you browse through YouTube? What are you exposed to in doing so? Personalized content? Relateable advertising? Trash?
What remains of the sounds once you've finished watching or have clicked away? What of the memories?

This project attempts to address some these issues and create an informational and artistic experience that results from often passive media consumption that occurs (and is encouraged) on a site like YouTube.

To run, install the dependencies:
1. `uv sync`
2. Run `uv run browser.py` to open a browser (Firefox or Chrome) and spend some time watching YouTube (or use it whenever you want to watch). Or just `uv run browser.py -m trending` for trending videos, `uv run browser.py -s 'asmr'` for a search term!
3. Run `uv run play.py -l keyterm` to begin audio playback of the video collection. 

Presented at [soundpedro2024 CHARIVARI](https://soundpedro.art/on-site-event-2024/) at Angels Gate Cultural Center in San Pedro, California.

<video src="https://github.com/jacksongoode/cacophony/raw/main/assets/cacophony.mp4" controls></video>

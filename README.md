# Weather Studio | Research Project 2

## What I Set Out to Do

Weather Studio is a Python tool for Autodesk Maya that helps artists create and animate weather and atmospheric effects. For Research Project 2, I decided to build on my original Assignment 2 tool rather than continue developing my earlier AI-assisted animation tool.

After experimenting with the animation tool, I realized I prefer animating characters manually. AI can help with certain tasks, but its results did not reliably follow my artistic directions. Weather Studio is a better fit for me because it supports the creative process instead of trying to replace a part of animation I enjoy doing myself.

**Original Assignment 2:** [pfa-week03](https://github.com/nyassin-cloud/pfa-week03)  
**Research Project 2:** [pfa-Research-Project-2](https://github.com/nyassin-cloud/pfa-Research-Project-2)

## What I Made

I expanded the original weather generator into a more versatile environmental tool. The main developments are:

- **Interactive wind:** Wind can affect scene objects, with user-adjustable movement and response.
- **Redesigned interface:** Reorganized and substantially redesigned the graphical user interface (GUI), with more controls and options.
- **Sky presets:** Different sky looks and color customization for setting a scene's mood.
- **Particle presets:** More weather/particle options with editable colors and appearance.
- **Animated skies:** Automatic time-of-day changes that users can customize over a shot.

The biggest change is that weather is no longer just a visual layer. I am working toward an environment that reacts to objects, changes over time, and remains under the artist's control.

## How to Run It in Maya

The current full Weather Studio script is large, so **do not paste the entire script into Maya's Script Editor**. Pasting it can make the editor appear frozen. Run it from a Python file instead.

### Using the Weather Studio launcher

1. Extract the **Weather_Studio_Maya_Launch.zip** archive.
2. Keep these two files together in the extracted folder:
   - `weather_studio_full.py`
   - `launch_weather_studio.py`
3. Open **Autodesk Maya**.
4. Go to **Windows > General Editors > Script Editor**, and select the **Python** tab.
5. Paste and execute this short command, changing the path if you extracted the files somewhere else:

```python
import runpy
runpy.run_path(
    r"C:\Users\free\Downloads\Weather_Studio_Maya_Launch\launch_weather_studio.py"
)
```

6. The Weather Studio interface should launch. Use its settings to choose and customize weather effects.

**Note:** The Windows path above is my local folder, not a path that will work on everyone's computer. The launcher ZIP is a separate local package; it is not currently included in this GitHub repository. The launcher reads `weather_studio_full.py` from the same folder. Running through the launcher avoids pasting a very large script, but it does not guarantee that every Maya interface or simulation issue is fixed.

### Original A2 version

The original Assignment 2 code is included as `weather_studio.py` in this repository, committed with the message **Starting point: A2**. It is kept unchanged so the original and expanded work can be compared. The full newer tool is still in development.

## Before and After Demonstration

- **Before (Assignment 2):** [Original project and demonstration](https://github.com/nyassin-cloud/pfa-week03)
- **After (Research Project 2):** Add a recording of the updated tool running on the same scene to show the difference.

## What I Learned

I learned more about building Maya tools with Python, connecting GUI controls to scene behavior, and designing an interface that makes complicated settings easier to use. Adding features also made me think more carefully about organization and performance.

My experience with the earlier animation tool changed how I think about AI. It was sometimes useful, but it often failed to follow specific instructions or understand what I wanted artistically. I learned that technology is most valuable to me when it supports an artist's decisions rather than attempting to replace their creative judgment.

## What Doesn't Work Yet

Weather Studio still needs more testing, especially in large, detailed Maya scenes. Wind interaction could become more physically convincing when it affects complex objects.

I also want weather to respond to characters: footprints and displaced snow when someone walks through a snowbank, splashes and ripples when someone steps into puddles, and contact interactions with rain. Those character interactions are **future goals**, not completed features.

The large full script has also caused freezing when pasted into Maya's Script Editor, which is why I prepared a launcher-based workflow. I still need to verify and improve its performance during actual GUI initialization and scene generation.

## What I Would Do Next

I would improve wind physics, add character-and-weather interactions, introduce transitions between weather types, expand the preset library, and test performance on bigger scenes. I also want to make the tool easier for other artists to install and use.

## Reflection

My aim is to make environmental work less repetitive without taking creative control away from artists. This expansion is significant to me because it moves Weather Studio beyond generating particles and toward building customizable, animated, interactive environments for storytelling.

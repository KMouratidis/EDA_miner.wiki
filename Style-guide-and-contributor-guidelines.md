Okay, so let's get the basics out of the way first: you need to write at least somewhat pythonic code. A few good starting points are: [PEP-8](https://www.python.org/dev/peps/pep-0008/) and [The Hitchhiker's Guide to Python](https://docs.python-guide.org/writing/style/). Also take a quick look at [this quick discussion](https://docs.python-guide.org/writing/structure/) about project structure (although I will go through our project structure later on).

Since this app is built entirely on Dash, it is a good idea to first get familiar with it. The [Dash docs](https://dash.plot.ly/) are the best place to start. Going through their tutorial, and then taking a quick look on each component library listed should get you up to speed with what you need to know about callbacks, the main feature of Dash, and more. If all you want to do is make cool visualizations and don't want to get boggled down in the details, do your graph and open an issue and we can add it together. A good place to start on visualizations is the [Plotly docs](https://plot.ly/python/) page. Dash graphs are mainly done in plotly, and we don't promise much for other libraries (but fire away anyway!). If you're a JS wiz with a react spellbook, then we love you a bit more (you can design your own components!). If you want a quick reference of the project structure, you can also view the temporary docs [here](https://kmouratidis.github.io/EDA_miner_public/docs/).

Now back to style. Regarding imports, consider this a personal peculiarity: I want them with a particular order, with a line separating each category. 
1. Import the core Dash libraries (e.g. `dash`, `dcc`, `html`)
2. Import other Dash components including any custom (e.g. `daq`, dash_table`)
3. Import modules from the app: first `server.app`, then other high-level modules, then anything else ordered by depth.
4. Import any other libraries necessary.


<details>
  <summary>Example</summary>

```from dash.dependencies import Input, Output, State
import dash_core_components as dcc
import dash_html_components as html

import dash_table
import visdcc

from server import app
from utils import cleanup, r
from menus import SideBar, MainMenu, landing_page
from apps import data_view, exploration_view
from apps.exploration_tabs import KPIs

from functools import partial
import pandas as pd
```
</details>

**Naming is extremely important.** Use plural for lists (e.g. `traces = [scatter]`) and singular with optional numbering for sole items (e.g. `trace1 = scatter`).

At least for now, modules in the top level of the app should probably not be modified. For other modules, there are docstrings with a few more words on whether work is encouraged in those modules. Do note:  **Any and every contribution is welcome**; those modules are just marked as such to notify beginners to be cautious, or they merely mark areas where we think improvements are needed - and easy to implement. Each module has its own guidelines (see `Notes to others` section at the top), which are there to give you a gereral idea of what you could do. **Advanced users can safely ignore all that. If you want to contribute but don't know where to start, find issues marked with `good first issue`.**  If you have some standalone code that works but don't know where that fits into the project, open an issue or a pull request. A few examples:
- Stylistic elements (UI/UX, CSS, themes, graph coloring)
- API integrations, data gathering & handling
- Machine Learning Algorithms (classes with a sklearn-like API: `.fit`, `.predict`, `.transform`)

You can get a rough idea about the various callbacks in the `images/callback_chains.png` (although this is very out of date). For the project structure outline, you can view `images/directory_tree.png`. It is extremely likely that after these you will still want an explainer; don't worry, even I spent much time searching around for the right file, more than I want to admit (and if you're awesome at structuring python projects... `;D`). The rough idea is as follows:
- Top level modules define the overall app including some utils; probably not the place to start playing.
- `/assets` is the place to go if you feel like adding some custom JS/CSS or storing your images
- `/apps/` is the place where the main logic happens. Each tab (top-level/level-1 menu) has its own:
  - `something_view.py` file which renders the main layout (level-2 menu). This simply delegates to the appropriate sub-module.
  - `something` package (folder), which defines the content for each choice of the level-2 menu.
    - The layout of the content div is defined here, usually a few dropdowns including any potential output (usually graphs, tables, ML stuff, or their placeholders)
    - A callback delegating the final call to your results (e.g. the actual rendering of the graphs)
    - Any other folder with package-specific utilities

We are not yet too keen on having this structure, but one with less modules feels slightly off as well considering the direction we want to take. Suggestion on this end are also welcome.
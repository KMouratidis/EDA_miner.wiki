Okay, so let's get the basics out of the way first: you need to write at least somewhat pythonic code. A few good starting points are: [PEP-8](https://www.python.org/dev/peps/pep-0008/) and [The Hitchhiker's Guide to Python](https://docs.python-guide.org/writing/style/). Also take a quick look at [this quick discussion](https://docs.python-guide.org/writing/structure/) about project structure (although I will go through our project structure later on).

Regarding imports, consider this a personal peculiarity: I want them with a particular order, with a line separating each category. 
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

At least for now, modules in the top level of the app should probably not be modified. For other modules, there are docstrings with a few more words on whether work is encouraged in those modules. Do note:  **Any and every contribution is welcome**; those modules are just marked as such to notify beginners to be cautious, they merely mark areas where we think improvements are needed - and easy to implement.  **If you want to contribute but don't know where to start, find issues marked with `good first issue`.**  If you have some standalone code that works but don't know where that fits into the project, open an issue or a pull request. A few examples:
- Stylistic elements (UI/UX, CSS, themes, graph coloring)
- API integrations, data gathering & handling
- Machine Learning Algorithms (classes with a sklearn-like API: `.fit`, `.predict`, `.transform`)

You can get a rough idea about the various callbacks in the `images/callback_chains.png`. For the project structure outline, you can view `images/directory_tree.png`. It is extremely likely that after these you will still want an explainer; don't worry, even I spent much time searching around for the right file, more than I want to admit (and if you're awesome at structuring python projects... `;D`).
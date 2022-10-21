## Folder Structure

This is tell you where the component must created.

> We are follow [Atomic Design Methodology](https://atomicdesign.bradfrost.com/chapter-2/) to craft interface design systems.

<ins>**Atoms**</ins> <br />
If atoms are the basic building blocks of matter, then the atoms of our interfaces serve as the foundational building blocks that comprise all our user interfaces. These atoms include basic HTML elements like form labels, inputs, buttons, and others that can’t be broken down any further without ceasing to be functional.

<ins>**Molecules**</ins> <br />
In chemistry, molecules are groups of atoms bonded together that take on distinct new properties. In interfaces, molecules are relatively simple groups of UI elements functioning together as a unit. For example, a form label, search input, and button can join together to create a search form molecule.

<ins>**Organisms**</ins> <br />
Organisms are relatively complex UI components composed of groups of molecules and/or atoms and/or other organisms. These organisms form distinct sections of an interface.

<ins>**Templates**</ins> <br />
Templates are page-level objects that place components into a layout and articulate the design’s underlying content structure. To build on our previous example, we can take the header organism and apply it to a homepage template.

<ins>**Pages**</ins> <br />
Pages are specific instances of templates that show what a UI looks like with real representative content in place. Building on our previous example, we can take the homepage template and pour representative text, images, and media into the template to show real content in action.

<br />

    ```
    .
    ├── ...
    ├── data                  # Json file for dummy data based on API response
    ├── dist                  # Distribution folder, is dynamically generated when using the vite build commands
    ├── public                # Directory contains your un-compiled assets such as image
    ├── src
    │   ├── libs              # All vue Component
    │   │   ├── atoms         # Likes button, label, checkbox, radio, etc.
    │   │   ├── molecules     # Likes card, newsletter, login-banner, etc.
    │   │   ├── organisms     # Likes header, footer
    │   │   ├── templates
    |   |   └── pages         # It's special case for specific product only likes
    │   ├── styles            # All sytling based on Vue Component booking-confirmation, booking-detail, etc.
    │   │   ├── atoms
    │   │   ├── molecules
    │   │   ├── organisms
    │   │   ├── templates
    |   |   └── pages
    │   ├── utils             # Helper functions that maybe used
    |   └── ...
    └── ...
    ```

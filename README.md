# Astral Gear

**An unofficial Astral Sorcery × Silent Gear compatibility addon for Minecraft 1.21.1 (NeoForge).**

Astral Gear brings selected Astral Sorcery materials into Silent Gear, with material stats, part-specific traits, and native Silent Gear coatings.

There will be no updates for this, it exists solely because I wanted to use starmetal on my tools. Stats and modifiers are most definitely not balanced and I don't care. Feel free to use this until someone who knows what they're doing makes a better/official compat layer mod thing.

> **Status: Experimental / interim alpha**
>
> The latest interim build is `0.1.5-alpha`. It has been tested by the maintainer in an ATM10 environment, but it is not an official release and may contain bugs or balance issues. Back up your worlds before testing.

## Features

- Adds Astral Sorcery-inspired materials to Silent Gear:
  - Aquamarine
  - Rock Crystal
  - Celestial Crystal
  - Starmetal
  - Infused Wood
- Adds material stats and part-specific traits.
- Adds native Silent Gear coatings for Aquamarine, Rock Crystal, Celestial Crystal, and Starmetal.
- Infused Wood is intended for main-material and tool-rod use; it does not have a coating.

## Compatibility

| Component | Target version |
|---|---|
| Minecraft | 1.21.1 |
| Mod loader | NeoForge |
| Astral Sorcery | 2.0.3.59 |
| Silent Gear | 4.2.1.1 |
| Silent Lib | 10.6.0 |

These are the versions used for the interim development build. Compatibility with other versions is not guaranteed.

**Silent Gems is not a required dependency.** Its JAR was used as a reference for Silent Gear material and trait data formats during development.

## Installation

1. Install Minecraft 1.21.1 with NeoForge.
2. Install the required versions of Astral Sorcery, Silent Gear, and Silent Lib.
3. Put the Astral Gear JAR in your `mods` folder.
4. Launch the game and check the log for loading errors.

For alpha testing, use a separate instance or a backup of your world.

## Generative AI disclosure

Astral Gear was developed with assistance from generative artificial intelligence (AI), including OpenAI's ChatGPT.

AI assistance was used during development for technical research, examining mod data formats, designing and generating data resources, troubleshooting, reviewing implementation ideas, and drafting documentation.

The human maintainer directs the project, makes the design decisions, and is responsible for reviewing and evaluating releases. AI-generated content is not assumed to be correct. Features may require additional testing, correction, or refinement. AI assistance does not replace software testing, attribution, or license compliance.

The use of AI assistance is disclosed here so that users can make an informed decision about the project's development process.

## Credits and acknowledgements

- **Astral Sorcery** — source of the themed materials and inspiration.
- **Silent Gear** and **Silent Lib** — material, part, trait, and coating systems.
- **Silent Gems** — reference examples consulted during development for Silent Gear data-driven materials and traits.
- **OpenAI ChatGPT** — generative AI assistance used during development, as described above.

Astral Gear is an unofficial community project. It is not affiliated with, endorsed by, or an official add-on from the creators of Astral Sorcery, Silent Gear, Silent Lib, or Silent Gems.

## Reporting bugs

Please use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) issue template. Include:
- Astral Gear version
- Minecraft and NeoForge versions
- Astral Sorcery, Silent Gear, and Silent Lib versions
- Other relevant mods or modpack name/version
- Steps to reproduce
- Relevant `latest.log` or crash report (remove personal information first)

## Contributions

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

MIT License

Copyright (c) 2026 Technetium

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Project status

This repository template is intended for the community-maintained interim project. If an official compatibility addon is released, this project may be archived, adapted, or discontinued.

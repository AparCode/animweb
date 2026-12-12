# AnimWeb: Computer Animation Assignments

[![Website](https://img.shields.io/badge/site-GitHub%20Pages-2ea44f)](https://aparcode.github.io/animweb/)

AnimWeb is the showcase site for my CSCI 712 (Computer Animation) assignments at RIT. Each assignment is a browser-based animation that I screen-recorded, and the site puts all of the recordings on one page.

**[View the Site](https://aparcode.github.io/animweb/)**

![Frames from the animation framework, billiards, particle motion and motion capture assignments](media/assignments-montage.png)

## Assignments

| # | Assignment | Recordings |
|---|---|---|
| 0 | Animation Framework | [Framework demo](assignment0_vid.mp4) |
| 1 | Keyframing | [Keyframing demo](assignment1_vid.mp4) |
| 2 | Billiards | [Basic shot](assignment2_vid.mp4), [heavy friction (0.85)](assignment2_heavy_fric_vid.mp4), [high coefficient of restitution (0.95)](assignment2_heavy_restitution_vid.mp4) |
| 3 | Particle Motion | [Particle demo](assignment3_vid.mp4) |
| 4 | Motion Capture | [Arms](assignment4_arms_vid.mp4), [legs](assignment4_legs_vid.mp4) |

The billiards videos run the same shot three times so you can compare the default settings with heavier friction and bouncier collisions.

## Limitations

- **Showcase Only** - This repository holds the website and the recordings. The animation source code is course work, so it isn't published here.
- **Large Videos** - The eight recordings add up to about 47 MB, so the page can take a moment to load.

## Running It Locally

The site is a single static HTML page. To view it locally, open `index.html` in a browser, or serve the folder with this command and open http://localhost:8000:

```bash
python -m http.server 8000
```

## Project Structure

```
animweb/
├── index.html            # The showcase page
├── assignment*_vid.mp4   # Screen recordings for each assignment
└── media/                # README banner
```

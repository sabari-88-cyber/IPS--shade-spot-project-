ShadeSpot: Where should we sit today?
A smart-seating dashboard for our college amphitheatre. Enter the temperature, the number of students and the time, and ShadeSpot shows where the shade is, how many students can sit on the stairs, and where the rest can go.
Live website: [WEBSITE LINK]
Poster: [WEBSITE LINK]/poster
Introduction to Problem Solving | B.Tech Computer Science Engineering (Cloud Technology and Information Security), Semester 1
Name: [YOUR NAME] | Roll No.: [ROLL NO.]
---
The problem
At lunch time the sun falls directly on every step of the college amphitheatre. There is no roof, and the only relief is one small shaded corner. Students sit in strong heat or crowd into the shade.
The solution
Three simple questions:
How hot is it?
How many students?
What time?
ShadeSpot then shows:
How it feels: the "feels like" temperature in the sun and in the shade, and how long it is safe to stay in the sun.
Where to sit: which parts of the stairs (North, Middle, South) are in shade at that time.
Who sits where: how many students should sit on the stairs, and how many should use ground-floor verandahs, corridors, the canteen or the trees.
Better timing: the nearest time with enough shade.
Charts and time slots: usable seats and feels-like temperature through the day, and every 30-minute slot colour-coded from 8:00 am to 5:30 pm.
Features
Scroll-driven intro: the word SHADESPOT is filled with the amphitheatre photo, and the camera zooms through a letter into the dashboard.
A top-view campus map with the shadows of the four 4-floor blocks moving through the day, and a "Play the day" button.
A Python program with the same idea, run from a simple menu.
A poster that fits any screen and can be saved as a PDF.
What is in this repository
File	What it is
`index.html`	The website and dashboard
`poster.html`	The poster. Press Ctrl+P and save as PDF to print it
`python/shade_solution.py`	The Python program (menu driven, no libraries needed)
`images/`	Photos of the college amphitheatre
`vercel.json`	Vercel settings (clean URLs)
How it works
The sun's height and direction are worked out from today's date, the time and the latitude.
Each of the four blocks (14 m high) casts a shadow away from the sun. The shadow length is the height divided by the tangent of the sun's height.
The stairs are split into three parts of about 80 seats. A part counts as shaded if at least 40% of it is inside a shadow.
"Feels like in the sun" is the temperature plus up to 9 °C, depending on how high the sun is.
Students are placed in the shaded seats first. The rest are spread over verandahs, corridors and the canteen or trees, and any extra are asked to come later.
Run it
Website: double-click `index.html` or `poster.html`. No installation is needed.
Python program:
```
python python/shade_solution.py
```
It needs Python 3.8 or newer and no extra libraries. Choose an option from the menu: analyse, enter your own measurements, change the weights, see the sun for every month, save a CSV file, or run the 8 self-tests.
Deploy on Vercel
Push this repository to GitHub.
On vercel.com choose Add New > Project and import the repository.
Set Framework Preset to Other. Leave the build command and output directory empty.
Click Deploy.
Assumptions
The amphitheatre is in the middle of the campus, with four blocks around it: North, East, South and West.
Every block has 4 floors, about 14 m high. The gate is on the East side.
The curved stairs sit on the west side of the plaza and face East. They are the same width all round, in three parts of about 80 seats.
Sun position is worked out for a South Indian campus, with the sun highest around 12:20 pm.
Costs, the "feels like" rule and the extra seating capacities (verandahs about 120, corridors about 120, canteen and trees about 80) are estimates, not measurements. The safe-time advice is a rule of thumb, not medical advice.
Credits
The scroll intro is a plain JavaScript port of Glyph Portal.
Glyph Portal © 2026 Christian Katzmann. MIT. Origin: UsefulPortal.astro on https://ktzm.dk.

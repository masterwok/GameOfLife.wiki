### About

I got bored one day and decided to implement Conway's Game of Life as a windows screensaver. I used the optimized algorithm from Michael Abrash's Graphics Programming Black Book (http://www.amazon.com/Michael-Abrashs-Graphics-Programming-Special/dp/1576101746). I keep the screen saver going by dropping multiple circles of different radii of alive cells around a point once the population density reaches a certain threshold this way the life doesn't fizz out.

The screen saver is almost completely configurable. Configurable items include:
* Cell Size, run at a larger value as to not eat up resources
* Seed population density, number of alive cells in the seed generation
* Max circle radius, maximum radius of the circle that is dropped to keep life going
* Circle drop threshold, drop circle when population density is x percent below seed cell count
* Cell color can be set to a specific RGB using color dialog or set to cycle through colors
* Max FPS

### Build

To get started, pull down the code and open the solution file in Visual Studio. Run time parameters include:
* /c - Open configuration form
* /s - Start screensaver
* /p:0000 - Start screen saver using window pointer "0000"

### Install

To install the screen saver, rename the complied binary "GameOfLife.exe" to "GameOfLife.scr" then right-click and choose install. This wil bring up the windows screensaver settings. To configure the screensaver click the "Settings" button. 
## 0.1 Framework/Sunlight (done)
* Find non-proprietary platform
* Salvage MATLAB work
* Skeleton Planet object
* Skeleton User object
* Skeleton display() method in ASCII
* rotate() method
* shine() method
* Port the region coordinates
* Find and use Python development environment
* Prototype the Github local development cycle

## 0.2 Bug fixes/Layers and regions (done 1/16/15)
* Fix rotation
* Fix sunshine distribution
* Updated Features Roadmap
* Port the per region example temperature data
* Regions/layers design
* Port the per region land/water split data
* Per region albedo
* Atmospheric layers design
* Water albedo design
* Water albedo vs. azimuth values ported from graph

## 0.3 Web page with world map showing sunlight
* Python-to-Web design (done 1/19/15)
* Water albedo as function of solar azimuth (done 1/19/15)
* Pre-Web prototype Feature Roadmap update (done 1/24/15)
* Python-to-Web Proof-of-concept (done 2/18/15)
* World map display: 1st rough HTML beta on private development server (done 3/3/15)
* CSS for roughed-out sunlight display (done 3/6)
* Data display typography design (5% done 3/6)
* Longitude offset correct
* Polar data positioning correct: colspan bug
* Feature Roadmap update after web development (65% done 3/7/15)

## 0.4 Dynamic updating
* Start Button as single-step update
* AJAX design
* AJAX Proof-of-concept
* Roughed-out AJAX
* Pause Button
* Interface object
* Framework for display selection: User.display_list
* Roughed-out data display selection
* Packages design

## 0.5 Temperature/One-layer atmosphere
* Enhance shine() with specific heat for temperature changes (15% done 1/9/15)
* glow() Method for radiative heat exchange
* Clone temperature layer giving surface and atmosphere temperature arrays
* One atmosphere layer with albedo, specific heat, glow(), and temperature
* Layer selection buttons
* Graphic Design improvements
* Upper atmosphere temperature design
* Barometric pressure design
* Temperature-based pressures loaded
* Feature Roadmap update

## 0.6 Two-layer atmosphere
* JSON save
* JSON load
* Exemplar temperature/pressure values to upper temperature arrays
* Barometric pressure selectable to display
* convect() Method draft
* Two-layer atmosphere
* Static snow cover with area tracking and albedo at poles
* Display sun location
* 12-item Settings page with (3) checkboxes implemented
* Simulation speed slider control


Further features are tracked; the wiki shows three releases ahead.
## Postponed features
* Mercator scaling of data display
* Initialize via JSON files
* Performance profiling design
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

## 0.3 Web page with world map showing per-region sunlight values (done 4/7/15)
* Python-to-Web design
* Water albedo as function of solar azimuth
* Pre-Web prototype Feature Roadmap update
* Python-to-Web Proof-of-concept
* World map display: 1st rough HTML beta on private development server
* CSS for roughed-out sunlight display
* Longitude offset correct
* AJAX design
* Data display typography design
* Feature Roadmap update after web development

## 0.4 Restart project after four-year hiatus and dynamic updating
* Polar data positioning correct: colspan bug (done 5/5/15)
* AJAX Reorientation (done 10/15/18)
* File I/O Preliminary Design (done 6/11/19)
* Feature Roadmap update (done 7/22/19)
* Reorient to project after four-year hiatus (70% done 7/22/19)
* Modularization (50% done 6/11/19)
* Start Button as single-step update (30% done 7/13/19)
* AJAX Proof-of-concept
* Roughed-out AJAX
* Pause Button

## 0.5 Temperature/One-layer atmosphere
* Interface object
* Port from CGI to Django framework
* Framework for display selection: User.display_list
* Enhance shine() with specific heat for temperature changes (15% done 1/9/15)
* glow() Method for radiative heat exchange
* Clone temperature layer giving surface and atmosphere temperature arrays
* One atmosphere layer with albedo, specific heat, glow(), and temperature
* Graphic Design improvements (55% done 2/8/16)
* Temperature-based pressures loaded
* Feature Roadmap update

## 0.6 Two-layer atmosphere
* Roughed-out data display selection
* Barometric pressure design
* Layer selection buttons
* Exemplar temperature/pressure values to upper temperature arrays
* Barometric pressure selectable to display
* convect() Method draft
* Upper atmosphere temperature design
* Two-layer atmosphere
* Static snow cover with area tracking and albedo at poles
* Feature Roadmap update

Further features are tracked; the wiki shows three releases ahead.
* Display sun location
* JSON save
* JSON load
* SQL Alchemy design
* SQL Alchemy proof-of-concept
* 12-item Settings page with (3) checkboxes implemented

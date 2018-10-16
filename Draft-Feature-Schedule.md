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

## 0.4 Dynamic updating
* Polar data positioning correct: colspan bug (done 5/5/15)
* File I/O Preliminary Design (65% done 9/18/18)
* Feature Roadmap update (70% done 9/27/18)
* Start Button as single-step update (30% done 7/10/15)
* AJAX Reorientation (Done 10/15/18)
* AJAX Proof-of-concept
* Packages design (40% done 9/18/18)
* Roughed-out AJAX
* Pause Button
* Interface object
* Framework for display selection: User.display_list

## 0.5 Temperature/One-layer atmosphere
* Port from CGI to Django framework
* Enhance shine() with specific heat for temperature changes (15% done 1/9/15)
* glow() Method for radiative heat exchange
* Roughed-out data display selection
* Clone temperature layer giving surface and atmosphere temperature arrays
* One atmosphere layer with albedo, specific heat, glow(), and temperature
* Graphic Design improvements (55% done 2/8/16)
* Upper atmosphere temperature design
* Temperature-based pressures loaded
* Feature Roadmap update

## 0.6 Two-layer atmosphere
* Barometric pressure design
* Layer selection buttons
* Exemplar temperature/pressure values to upper temperature arrays
* Barometric pressure selectable to display
* convect() Method draft
* Two-layer atmosphere
* Static snow cover with area tracking and albedo at poles
* Display sun location
* Feature Roadmap update
* 12-item Settings page with (3) checkboxes implemented

Further features are tracked; the wiki shows three releases ahead.
* JSON save
* JSON load
* SQL Alchemy design
* SQL Alchemy proof-of-concept

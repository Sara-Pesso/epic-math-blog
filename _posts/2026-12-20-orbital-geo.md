---
layout: post
title: Satellite Spotting! (Part 1)
date: 2026-12-23
description: TLEs and Kepler's Equations
tags: [python, satellite, geometry]
categories: [blog]
featured: true
marimo: true
related_posts: false
related_publications: true
toc:
  sidebar: left
---

# Introduction
The format of this blog series is going to be a little different. This is a Python project I actually completed over a year ago. In short, it's a GUI that allows the user to select a satellite (of those available on Celestrak, a satellite tracking website), insert their address and a time window, then uses that data to generate a graphic showing when (time, UTC) and where (azimuth and elevation) the selected satellite is visible to the user's address during the selected time window.

I am going to break down each part of script in a different blog post, and really dig into the mathematics and methods used at each step. But, most (if not all) of the working Python scripts will be on the [Projects]() site (generated from the ```marimo``` branch of the [Satellite Spotter Github]()), with references to the appropriate posts in the comments. My intention is make it easier to follow, and to be able to use the blogs as documentation for the GUI, available on the [```main``` Github branch](). 

Basically ... TOD0

- Two-Line Element (TLE) retrieval (using Celestrak API)
- Keplerian and SGP4 propagation using the TLE orbital elements
- Azimuth and elevation calculations (including range and line-of-sight [LOS])
- Proportional navigation to describe how to track the satellite across the sky

 
# TLE Breakdown
First, we will need to extract the orbital elements from the TLE. The format is as follows:

## Example TLE

```
ISS (ZARYA)             

1 25544U 98067A   26357.96178094  .00004904  00000+0  93929-4 0  9999

2 25544  51.6328  80.8067 0006726 160.5949 199.5297 15.49970573601178
```

### Line 1: Metadata, Epoch, and Drag
<div class="table-responsive" markdown="1">

| Column(s) | Field Name | Description| Example |
| :--- | :---: | :---: | ---: |
| 1 | Line | Line Number | 1 |
| 3-7 | NORAD ID | Unique 5-digit NORAD ID | 25544 |
| 8 | Classification | U = Unclassified, C = Classified, S = Secret | U |
| 10-11 | Launch Year | Last two digits of the launch year | 98 |
| 12-14 | Launch Number | Sequential launch number of that year (i.e., $98067 = 67^{th}$ launch of 1998) | 067 |
| 15-17 | Piece of Launch | A = Primary Payload, B = Secondary (rocket body, etc.) | A |
| 19-20 | Epoch Year | Last two digits of the year of observation | 26 |
| 21-32 | Epoch Day | Fractional day of the year (UTC). For example, 147.25 is the $147^{th}$ at 0600 | 357.96178094 |
| 34-43 | First Derivative of Mean Motion | Half the rate of change of mean rotation ($\frac{rev}{day^2}$), representing orbital decay or acceleration | .0000490 |
| 45-52 | Second Derivative of Mean Motion | One-sixth the second time derivative of mean motion ($\frac{rev}{day^3}$). Assume a decimal at the start, with the last two characters as base-10 exponent: $0.00000 x 10^0$ | 00000+0 |
| 54-61 | BSTAR Drag Term | Radiation pressure / atmospheric drag coefficient ($R_e^{-1}$). Format is implied decimal, plus exponent: $0.93929 x 10^{-4}$ | 93929-4 | 
| 63 | Ephemeris Type | Specifies the orbital model used to generate the data (0 = SGP4) | 0 |
| 65-68 | Element Set Number | An incrementing counter showing how many TLEs have been generated for this object. | 999 |
| 69 | Checksum | A modulo-10 checksum for Line 1 (sum of all digits in the line, counting - as 1 and ignoring letters/spaces/+/., mod 10). | 9 |

</div>

### Line 2: Classical Orbital Elements
<div class="table-responsive" markdown="1">

| Column(s) | Field Name | Description| Example |
| :--- | :---: | :---: | ---: |
| 1 | Line | Line Number | 2 |
| 3-7 | NORAD ID | Unique 5-digit NORAD ID | 25544 |
| 9-16 | Inclination | The tilt of the orbit, relative to Earth's equator (0 to 180 degrees) | 51.6328 |
| 18-25 | Right Ascension of Ascending Node (RAAN) | Angle from the vernal equinox to the point where the orbit crosses the equator going north (degrees). | 80.8067 |
| 27-33 | Eccentricity | Shape of the ellipse (unitless, decimal point assumed at the front: 0.0006726). 0 is a perfect circle. | 0006726 |
| 35-42 | Argument of Pedigree |Angle from the ascending node to the orbit's closest point to Earth (degrees). | 160.5949 |
| 44-51 | Mean Anomaly | Where the satellite is along its orbital path at the epoch time (degrees, 0° to 360°).| 199.5297 |
| 53-63 | Mean Motion | Number of complete orbits the satellite makes around Earth per day (revolutions/day). | 15.49970573 |
| 64-68 | Revolution Number at Epoch | Total number of orbits completed since launch up to the epoch time. | 60117 |
| 69 | Checksum | Modulo-10 checksum for Line 2| 8 |

</div>

# Kepler's Equation

Kepler's equation is as follows:

$$M = E - e\sin(E)$$

Where:
-  $E$ is the *eccentric anomaly*. This is auxiliary angle on an enclosing orbit, used to map the where the satellite is along an ellipse.

- $M$ is the *mean anomaly*. This is the angle proportional to the time since *periapsis*. Periapsis being the point of the orbit where the satellite is closest to Earth's center of mass. 

- $e$ is the *eccentricity*, or shape parameter, of the (assumed) elliptical orbit. 

Kepler's is a *transcendental* equation. This just means you cannot use standard arithmetic operations (that is, addition, multiplication, etc.) to solve for a satellite's position, $E$. These typically require limiting processes like infinite series or integration to solve.  

Under the assumption of a near circular orbit, that is with eccentricity significantly less than 1 (i.e., $e << 1$) Kepler's Equation simplifies using a Taylor series expansion. 

The benefit of making this assumption is that in this for Kepler's lets us calculate a satellite's position as a function of time, rather than iteratively. 
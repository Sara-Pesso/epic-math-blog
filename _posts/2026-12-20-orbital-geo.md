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

## Introduction

## TLE Breakdown
First, we will need to extract the orbital elements from the TLE. The format is as follows:

## Example TLE

```
ISS (ZARYA)             

1 25544U 98067A   26357.96178094  .00004904  00000+0  93929-4 0  9999

2 25544  51.6328  80.8067 0006726 160.5949 199.5297 15.49970573601178
```

### Line 1:
| Column(s) | Field Name | Description| Example |
| :--- | :---: | :---: | ---: |
| 1 | Line | Line Number | 1 
| 3-7 | NORAD ID | Unique 5-digit NORAD ID | 25544
| 8 | Classification | U = Unclassified, C = Classified, S = Secret | U
| 10-11 | Launch Year | Last two digits of the launch year | 98
| 12-14 | Launch Number | Sequential launch number of that year (i.e., $98067 = 67^{th}$ launch of 1998) | 067
| 15-17 | Piece of Launch | A = Primary Payload, B = Secondary (rocket body, etc.) | A
| 19-20 | Epoch Year | Last two digits of the year of observation | 26
| 21-32 | Epoch Day | Fractional day of the year (UTC). For example, 147.25 is the $147^{th}$ at 0600 | 357.96178094
| 34-43 | First Derivative of Mean Motion | Half the rate of change of mean rotation ($\frac{rev}{day^2}$), representing orbital decay or acceleration | .0000490
| 45-52 | Second Derivative of Mean Motion | One-sixth the second time derivative of mean motion ($\frac{rev}{day^3}$). Assume a decimal at the start, with the last two characters as base-10 exponent: $0.00000 x 10^0$ | 00000+0
| 54-61 | BSTAR Drag Term | Radiation pressure / atmospheric drag coefficient ($R_e^{-1}$). Format is implied decimal, plus exponent: $0.93929 x 10^{-4}$ | 93929-4 
| 63 | Ephemeris Type | Specifies the orbital model used to generate the data (0 = SGP4) | 0
| 65-68 | Element Set Number | An incrementing counter showing how many TLEs have been generated for this object. | 999
| 69 | Checksum | 
	A modulo-10 checksum for Line 1 (sum of all digits in the line, counting - as 1 and ignoring letters/spaces/+/., mod 10). | 9

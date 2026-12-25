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
| 19-20 | Epoch Year | Row 2, Col 3 |
| 21-32 | Epoch Day | Row 2, Col 3 |
| 34-43 | First Derivative of Mean Motion | Row 2, Col 3 |
| 45-52 | Second Derivative of Mean Motion | Row 2, Col 3 |
| 54-61 | BSTAR Drag Term | Row 2, Col 3 |
| 63 | Ephemeris Type | Row 2, Col 3 |
| 65-68 | Element Set Number | Row 2, Col 3 |
| 69 | Checksum | Row 2, Col 3 |

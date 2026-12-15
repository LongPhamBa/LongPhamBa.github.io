---
# Date of the portfolio entry
date: 2026-12-15
title: "Multi-Sensor Ultrasonic Distance Measurement"
weight: 75
featured: false
category: "Engineering Projects"
area: "Sensing"
status: "Team course project"
summary: "An Arduino reads four SRF05 sensors to find the nearest object. A filter screens out unusual readings before a separate Python analysis compares the distances with known references."
thumbnail: figure.svg
credit: "Mean distance error · Four measured series, 30 readings each."
alt: "Mean distance errors at 8, 16, 24 and 80 cm, with the largest negative deviation at 80 cm"
caption: "Mean reading minus reference, recalculated from 30 entries per distance in Ham_quan_he.py. The assumed 3 cm series is excluded."
sources: [{"label":"Code","url":"https://github.com/LongPhamBa/SRF05-distance-measurement_Sensors-and-Signal-Processing_20251_Hust"},{"label":"Report","url":"https://github.com/LongPhamBa/SRF05-distance-measurement_Sensors-and-Signal-Processing_20251_Hust/blob/main/docs/bao-cao.pdf"},{"label":"Data","url":"https://github.com/LongPhamBa/SRF05-distance-measurement_Sensors-and-Signal-Processing_20251_Hust/blob/main/analysis/Ham_quan_he.py"}]
---

## Choosing a reading

A single stray echo can make an object seem closer than it is. The firmware triggers the sensors in sequence, rejects nonpositive readings and keeps the shortest valid distance in each scan. Across seven scans it uses the median and median absolute deviation to identify outliers. An empty batch produces a separate serial message.

## Checking the measurement scale

The January 2026 course report describes a two-person project. The analysis script lists 30 values at each reference distance. At 8 cm the mean is 7.943 cm. At 80 cm it is 79.640 cm. The chart shows the signed differences so that small offsets remain visible.

The script also includes a synthetic series of thirty identical 3 cm values in its linear fit. That point cannot establish accuracy at close range. The four other series describe the listed conditions only. Target orientation and material would need separate tests.

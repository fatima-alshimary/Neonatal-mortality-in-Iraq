# Newborn deaths in Iraq compared to our neighbours

My first Python project.

## Why I did this

In 2026 I worked in a neonatal intensive care unit in Babylon, Iraq, as part of my training year as a pharmacist. We lost newborns almost every week, and I kept asking myself: is this normal? Are other countries like us?

I tried to find data for 2025 and 2026 but there wasn't any. So I used the older data and looked at how Iraq changed around the hard years: 1991 (Gulf War and sanctions), 2003 (the invasion) and 2014 (ISIS).

## What I compared

Neonatal mortality (babies who die in the first 28 days, per 1,000 born alive) in Iraq vs all 6 countries that border it: Iran, Jordan, Turkey, Saudi Arabia, Syria and Kuwait, from 1990 to 2024.

Data: Our World in Data (World Bank / UN estimates). A copy is saved in this repo as neonatal_mortality.csv.

## What I found

- In 1991 Iraq was already a bit worse than the neighbours' average.
- The neighbours improved faster after that, especially in the 1990s, and the gap got bigger.
- The gap was biggest around 2007 and has been getting smaller since.
- In 2024 Iraq's rate was still about double theirs. That's around 7,700 extra newborn deaths a year.
- In this data Iraq never goes up during the wars, but the numbers are smoothed estimates, so I can't say there was no rise.

## Mistake I made

At first I got about 800 extra deaths a year instead of about 7,700. The data was per 100 births and I didn't check. Lesson learned: check the units first.

## Limits

The numbers are UN estimates, and in war years real records were probably missing. Some neighbours are much richer than Iraq, so it's not a fully fair comparison. The timing matches the wars, but this doesn't prove the wars caused the gap. This is a first learning project, not research.

## Tools

Python, pandas, matplotlib, Jupyter Notebook

## What's next

I want to learn more data analysis and maybe look at causes, like infections and antibiotic resistance in Iraqi NICUs, if I can find the data.

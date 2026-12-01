---
title: "Connecting Raw Well Logs to S&P Global Energy Well Data"
date: 2026-12-06T10:00:00-06:00
categories:
  - Energy
tags:
  - Databricks
  - S&P Global Energy
  - Oil & Gas
  - Well Logs
  - Upstream
  - Data Engineering
---

{% raw %}<img src="/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/blog_image.jpeg" alt="">{% endraw %}

## The Upstream Learning Curve

I recently attended an S&P Global Energy Upstream Round Table event here in Calgary and I got to have some great conversations about the upstream space here in Canada. There were lots of great discussions around how Canada is well-positioned with an immense NGL resource base. The folks over at S&P Global Energy published some great research around this in [Nation Building through LNG and NGLs: Powering Canada’s Economic Growth, Trade and Global Energy Security](https://www.spglobal.com/en/research-insights/special-reports/nation-building-through-lng-and-ngls-powering-canadas-economic-growth-trade-and-global-energy-security). Canada has a great opportunity ahead of it, but we have lots of work to do to make it happen!

I would say upstream is an area of oil & gas I am least familiar with and I have been trying to learn as much as I can about it both working with upstream customers here in Calgary and spending time reading, exploring, and learning with upstream data in Databricks.

A recent conversation has inspired me to dig into well logs and see what we can do with this data in Databricks. I was able to find some well logs on the [Kansas Geological Survey](https://www.kgs.ku.edu/PRS/Scans/Log_Summary/index.html) website. I loaded these into Databricks and started exploring them.

---

## What Exactly Is a Well Log?

One of the conversations I had at the event was around well logs. The gentleman I was speaking to gave me a great overview of what a well log is and what it contains, and I stumbled upon this great [blog](https://plotly.com/blog/well-log-plot-guide/), going into a bit more detail. Long story short, a well log "plot draws measurements made down a borehole against depth, with depth increasing down the page and each kind of measurement in its own column (a track), so a geologist can read across every track at one depth".

Well logging is the practice of making a detailed record (a well log) of the geologic formations penetrated by a borehole, and this can happen before and after drilling.

It seems like this activity aims to answer a number of questions pertinent to the commercial viability of the well. It is expensive to drill, and depending on depth, location, and complexity, cost can vary greatly.

When you look at historical data from the [U.S. Energy Information Administration](https://www.eia.gov/dnav/pet/pet_crd_wellcost_s1_a.htm) (EIA), the financial escalation of the industry becomes apparent. In 2002, the average cost to drill a crude oil well in the U.S. was roughly $882,000. By 2007, as the industry began chasing more complex targets, that average had surged to over $4 million per well.

E&P (Exploration & Production) companies take on a massive amount of risk drilling these wells. They need as much data at their disposal as possible to make educated decisions on how to complete the well they just drilled, and exactly where to drill the next one. This makes well logs one of the most valuable datasets an energy company owns.

---

## Decoding the Data: The LAS File Format

All of these underground measurements eventually end up in a file format known as LAS (Log ASCII Standard). Created by the Canadian Well Logging Society in the late 1980s, [LAS](https://en.wikipedia.org/wiki/LAS_file_format) is the industry standard for storing and transferring well log data.

Opening an LAS file in a text editor, you will notice the format is quite unique. Thankfully, with the help of your favorite agent harness, it is easy to generate some code to parse them.

Here is an image of a sample LAS file I pulled from the Kansas Geological Survey website.

![Sample LAS File](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/sample_las_file.png){: style="display:block; margin:0 auto;" }

The top half of the file contains semi-structured metadata that provides the critical context for the numbers below it.

The `~W` (Well) block acts as the ID badge. In our example, we can see this is the "WERTH #4" well, operated by "JOHN O. FARMER, INC." in Ellis County, Kansas. Most importantly for data engineers, we can see the UWI (Unique Well ID) is listed as 15-051-27103.

The `~C` (Curve) block serves as the column headers for the data table. It tells us exactly which measurements are included. This file carries a typical Kansas open-hole suite:

| Curve | What it measures | Why it matters |
|---|---|---|
| GR | Gamma ray (natural radioactivity) | Shales read high, clean carbonates and sands read low |
| SP | Spontaneous potential (mV) | Deflections mark permeable beds |
| RILD, RILM, RLL3 | Deep, medium and shallow resistivity | Oil and gas resist current; salty water conducts it |
| NPOR, DPOR | Neutron and density porosity (%) | How much pore space the rock has |
| MN, MI, MCAL | Microlog resistivities and caliper | Signs of permeability, and the hole diameter |

Mnemonics can mislead, though. RHOC looks like bulk density, but in this file it's the density correction the tool applied (values around 0.08 g/cc). A column name is not a definition.

The bottom half of the file, starting right after the `~A`, is the depth-indexed log data.

```plaintext
~A  Depth       DEVI        DPOR        DTMP        NPOR ...
     4.0000   -999.2500   -999.2500   -999.2500   -999.2500 ...
     4.5000   -999.2500   -999.2500   -999.2500   -999.2500 ...
```

This is a massive, space-delimited block of numbers. The first column is always depth (starting at 4.0000 feet here and stepping down by 0.5 feet). The subsequent columns correspond to the curves defined in the `~C` block.

You'll also notice a lot of -999.2500 values at the top. The header defines this as the NULL value. In this file, the porosity and density curves (DPOR, NPOR, RHOC) only start at about 2,950 feet, while GR, SP, and the resistivity curves have values much higher up.

### Visualizing the Data

When a geologist uses specialized desktop software to open that messy LAS text file, the software reads those depth-indexed numbers and renders them visually. Here is the plot generated directly from one of the LAS files:

![LAS Visual](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/visual_las.png){: style="display:block; margin:0 auto;" }

Just like the physical well bore, the depth on the Y-axis increases as you go down the page, starting near zero at the surface and dropping down to roughly 3,650 feet at the bottom.

In the left track, the green squiggly line represents the Gamma Ray (GR) measurements. When the line kicks far to the right, it usually indicates shale; when it pulls back to the left, it indicates reservoir rocks like sandstone or limestone. In the right track, the black line is the Deep Resistivity (RILD), plotted on a logarithmic scale. Large kicks to the right mean high resistivity, which is one of the things operators look for to spot trapped hydrocarbons.

You will also notice the tan shaded area at the bottom covering roughly the final 700 feet. This is the "porosity pass." Because running logging tools is expensive, operators often log Gamma Ray and Resistivity for the entire well to map the geology, but only run the additional Porosity tools across their specific target zone at the bottom where they intend to produce oil.

### The Data Engineering Challenge

While a human geologist needs this visual plot to instantly "see" the target zone, data pipelines need the raw LAS data parsed into Databricks to analyze these squiggly lines mathematically across 10,000 wells at once.

Each file opens with dozens of lines in the form `MNEM.UNIT VALUE: DESCRIPTION`, such as `STRT.FT 4.0000: START DEPTH`. The data block is whitespace-separated with uneven spacing, and some files wrap a single depth record across several lines. Missing readings are written as a sentinel (usually -999.2500) that will quietly wreck your averages if you don't catch it. The headers are messy too: template placeholders like COMPANY or API NUMBER instead of real values, five different date formats, and a well identifier that might sit in API, UWI or APIL.

With the help of [Genie Code](https://docs.databricks.com/aws/en/genie-code/), I wrote a small LAS parser of about 80 lines, in pure Python with no dependencies, and let Spark handle distributing the workload. `spark.read.format("binaryFile")` loads each file as a single row, and `mapInPandas` runs the parser across the cluster. The parser splits out the `~W` well header, `~C` curve list and `~A` data block, swaps each file's declared NULL value for a real null, and normalizes the well identifier into a clean 10-digit API number. From there it's all native Spark: hashing to flag duplicate files, standardizing header fields, and reshaping the logs into long format.

The result is three documented Delta tables. One row per log file, a catalog of every curve with its depth coverage, and 52 million depth-indexed measurements clustered for fast single-well queries. In about 15 minutes of compute time, 374 legacy text files became a queryable, multi-county well-log database, ready to join with S&P Global well and production data.

---

## Why Bring This Data into Databricks

There are a few reasons to bring well logs into Databricks, but the main one is unlocking field-wide scale. While parsing a single LAS file in a standard Python script is incredibly easy, the real magic happens when you use a Lakehouse architecture to blend thousands of those parsed logs with your other corporate data.

S&P has a variety of [upstream datasets](https://energy.spglobal.com/2023-nam-upstream-solutions-contact-us.html) that can add a lot of value here!

By centralizing this data in Databricks, you stop analyzing well logs in a vacuum. Instead, you can join your raw subsurface data with your internal operational datasets and enriched market intelligence from S&P Global to unlock massive use cases. Some ideas that come to mind are:

- **Completion Optimization (Frac Design):** You know what the rock looks like from your well logs (Gamma Ray, Porosity). You know exactly how you fractured it from your internal completions data (proppant volume, pump pressure). By joining this in Databricks with S&P Global’s basin-wide production data, you can answer interesting questions like: "Did our specific frac design in this specific rock type yield a better 90-day initial production (IP90) rate than our competitors drilling in the same formation?"
- **Competitor Benchmarking & M&A:** Your well logs give you high-resolution truth about the geology under your specific leases. By joining your logs with S&P Global’s vast database of competitor well locations, drilling trajectories, and historical production, your team can identify basin "sweet spots." If S&P data shows a competitor is producing poorly from a zone that your logs prove is highly saturated, their acreage might be a prime acquisition target.

---

## Kansas Well Log Explorer

To visualize how well log data and S&P data could fit together, I built a Databricks App using [Genie App Builder](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/genie-app-builder#requirements-and-availability). The LAS Delta tables are joined to the S&P Global share at query time on the 10-digit API, and every query runs under the signed-in user's permissions.

### Well Explorer

![Kansas Well Log Explorer 1](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/kansas_well_log_explorer_1.png){: style="display:block; margin:0 auto;" }

All 374 log files are on a map and in a filterable table. You can filter by county, operator, well status from S&P, service company and log date. You can also filter by curve, for example to find wells with a density log covering 3,000–3,500 ft. Each file is tagged by how well it matched S&P. It could be one well, several wells (sidetracks and re-entries), no match, or no API at all.

I can pan around the map and click any well. That opens its Well Detail page, which puts the LAS header next to S&P's master record and highlights any disagreement. For MINIUM R #1-32, S&P knows the well as SHAW, a reminder that free-text LAS headers can't be trusted as join keys. Below that are all the LAS files that share the same API, along with S&P's own list of logging jobs, so you can see when S&P knows of runs we don't hold. There is also a table of statistics for each curve, an interactive log plot with depth increasing down the page, and S&P lease production over time. Each panel is a small query that runs as the signed-in user. The log plot reads only the samples it needs from 52 million rows and thins them to about 2,000 points per curve.

In the first screenshot, we can see some details around the discrepancies between the raw LAS header and the trusted S&P Global master record.

![Well Detail 1](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/well_detail_1.png){: style="display:block; margin:0 auto;" }

The app automatically highlights fields that differ between the two datasets. In this example, the raw text inside the LAS file claims the well is named "MINIUM R #1-32" and operated by "CULBREATH OIL & GAS". However, the S&P Global master record shows the well is actually named "SHAW" and is operated by "AMERICAN WARRIOR INC".

Additionally, the bottom panels show a great example of data enrichment. While our local database only holds one LAS file for this API (a Halliburton run), the S&P log jobs table reveals there have actually been 12 different logging jobs recorded for this well by a company called LOG-TEC. This instantly tells a data engineer or geologist that there is more data out there to hunt down if they need a clearer picture of this specific well.

![Well Detail 2](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/well_detail_physical.png){: style="display:block; margin:0 auto;" }

The second screenshot dives into the physical reality of the well. It provides a tabular breakdown of the 35 curves identified in the LAS file, showing depth ranges, null percentages, and statistical minimums and maximums. Below that, an interactive log plot renders the raw depth data visually. It allows geologists to zoom and pan through tracks for Gamma Ray (GR), Spontaneous Potential (SP), Resistivity (RT), and Porosity (RHOB, NPHI, PE). Because this data is structured in Delta tables, that app is querying a massive 52-million row dataset in real-time, pulling only the samples it needs and thinning them to about 2,000 points per curve for fast rendering.

![Well Detail 3](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/well_detail_3.png){: style="display:block; margin:0 auto;" }

Finally, the third screenshot shows the true power of blending this data. We are no longer just looking at physical geology; we are looking at commercial output. The bottom panel joins the well to S&P Global's historical lease production data, charting the monthly volumes of oil, gas, and water from April 2006 through July 2026. It also provides the cumulative totals, showing this specific lease has produced 60,299 barrels of oil. This is the ultimate "why." By structuring raw LAS files in Databricks and joining them to S&P Global production data via the UWI, an energy company can instantly correlate the specific porosity and resistivity measurements in screenshot two with the actual commercial oil volumes in screenshot three.

### Data Quality

![Data Quality](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/data_quality.png){: style="display:block; margin:0 auto;" }

We never use data unless we understand its quality.

No data engineering pipeline is complete without addressing data quality, and raw well logs are notoriously messy. The Data Quality tab in the app provides a bird's-eye view of how successfully our parsed LAS files joined to the S&P Global master records.

Even with a relatively small sample of 374 parsed files, the dashboard instantly flags the real-world anomalies: 40 files were exact byte-identical duplicates, 88 files were completely missing an API number, and 3 files had an API but couldn't be matched to any well in the S&P database. We can also see metadata trends, like the fact that the vast majority of our files contain between 11 and 40 different curve measurements. 

Instead of just failing silently, the app makes these anomalies actionable by providing a "Review queue". This table isolates the 91 files that failed to match (either due to no API or no S&P match) and extracts their raw header fields—like county, section-township-range, company, and well name. This gives a data engineer or geologist the exact context they need to manually look the well up, track down the correct UWI, and fix the broken link. 

### Ask the Data 

A Genie space over the LAS tables and the S&P views lets you mix log readings with S&P well data in plain English. A question like this one needs wireline log measurements, S&P well status, and S&P production in the same query:

"Which dry, abandoned, or low-producing wells (no S&P production or under 10,000 bbl cumulative lease oil) have at least 20 continuous feet with gamma ray under 50 API, deep resistivity over 20 ohm-m, and density porosity above 12%? List the operator, county, status, and depth interval."

This question looks for bypassed pay: wells that were written off or underperformed, but whose logs still show a clean, porous, resistive interval. Operators use this kind of screen to find re-entry and recompletion candidates, and acquirers use it to spot undervalued acreage. It's the competitor benchmarking and M&A idea from earlier in this post, turned into a single question.

The first answer was wrong, and it's worth explaining how. Genie returned 124 intervals, and almost none of them held up. The mistakes were the same traps from the LAS section:

- It treated RLL3, the shallow resistivity curve, as deep resistivity.
- It counted readings taken while the tool was in mud or casing as rock. Bulk density near 1 g/cc is drilling fluid, not formation.
- It skipped files that store porosity as a fraction (0.12 rather than 12) and files that record depth upward.
- It labeled wells with no API number as having "no S&P production", when they simply couldn't be matched.

None of this was a SQL problem. The SQL did exactly what it was told. The problem was missing domain context, so I added these rules to the Genie space's instructions, along with a worked example query.

![Ask the Data](/blog/assets/images/blog_images/connecting-raw-well-logs-to-s&p-global-well-data/ask_the_data.png){: style="display:block; margin:0 auto;" }

The same question now returns 21 intervals across 17 wells, in under a minute. Most of them still aren't pay. 19 of the 21 sit between roughly 300 and 1,650 ft, and in western Kansas that depth is likely shallow chalk or freshwater sand. Those layers pass a gamma ray, resistivity and porosity screen without holding any oil. 

Two deeper intervals are the ones worth a closer look:

| Operator | County | S&P status | Interval (ft) |
|---|---|---|---|
| LEBSACK OIL PROD INC | Finney | Oil producer | 4,134.5 to 4,159.5 |
| MERIT ENERGY CO LLC | Kearny | Oil producer | 4,110.0 to 4,162.75 |

Both are listed by S&P as oil producers but have no linked production records. That's more likely a gap in the production link than a sign that the wells never produced, and it's the kind of thing you'd want to chase down before calling either one a candidate.

That's the real lesson from this question. Getting the join right was the easy part. Getting a trustworthy answer took the same care as the parsing: knowing which curve is which, what units it's in, and when a reading isn't rock at all.

A screen like this is a starting point for a petrophysicist, not a replacement for one. Confirming pay would still need water saturation and cutoffs specific to each formation.

---

## Conclusion

This project started as a curiosity. I wanted to see what it would take to get raw well logs into a format where they could be joined with commercial well data from S&P Global. The answer is: not that much.

374 LAS files, an 80-line parser, and about 15 minutes of compute time gave us three clean Delta tables and 52 million depth-indexed measurements ready to query. The Genie App Builder let me stand up an interactive explorer without writing a front end, and the S&P join on the 10-digit API number filled in the gaps that raw LAS headers can't be trusted to provide (operator names, well status, production history).

I think the most interesting part of this exercise was seeing how much value falls out once you stop treating well logs as standalone files. The moment you join subsurface measurements with production data and well metadata in one place, questions that used to require a geologist, a petrophysicist, and a data analyst all sitting in the same room become a single query to start the conversation. The bypassed pay screen at the end of this post is a good example. That question touches LAS curves, S&P well status, and S&P production history all at once, and it ran in seconds.

I am still very much learning the upstream space. I am not a geologist or a petrophysicist, and confirming pay from a log still requires domain expertise and formation-specific cutoffs that I don't have. But I think the data engineering pattern here is solid, and it scales. If 374 files from Kansas work, 50,000 files from a corporate log library work the same way.

If you're working with well log data and want to try something similar, I'd love to hear from you.

Thanks for reading 😀
# Personal Space Weather Observatory

Fadil Inceoglu's space-weather observatory, hosted at [fadilinceoglu.github.io](https://fadilinceoglu.github.io/).

- `index.html` serves a solar-first dashboard with an enlarged-image viewer, solar counts and observation times, and L1 and GOES measurements.
- Observation times and publication times are shown separately. The solar image and counts update once daily, with a 30-hour freshness warning; NOAA timestamps are parsed and plotted in UTC.
- L1 controls cover the available 24-hour feed; GOES controls cover up to seven days.
- `dashboard/` and the former `founder/` pages redirect to the homepage.
- One cloud job is scheduled daily at 12:35 UTC to update the solar image and CH/AR metadata in `data/`. The browser fetches solar-wind and GOES chart data directly from NOAA SWPC every minute. Shock/SSC event detection and GloTEC processing are stopped.
- Contact: [fadil.inceoglu@gmail.com](mailto:fadil.inceoglu@gmail.com).

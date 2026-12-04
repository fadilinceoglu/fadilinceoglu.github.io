# Personal Space Weather Observatory

Fadil Inceoglu's space-weather observatory, hosted at [fadilinceoglu.github.io](https://fadilinceoglu.github.io/).

- `index.html` serves a solar-first dashboard with an enlarged-image viewer, solar counts and observation times, L1 and GOES measurements, and research detections.
- Observation times and publication times are shown separately. Solar freshness is independent of the space-weather analysis; NOAA timestamps are parsed and plotted in UTC.
- L1 controls cover the available 24-hour feed; GOES controls cover up to seven days.
- `dashboard/` and the former `founder/` pages redirect to the homepage.
- Automated cloud jobs update the solar image and detection files in `data/`; the browser fetches solar-wind and GOES chart data from NOAA SWPC.
- Contact: [fadil.inceoglu@gmail.com](mailto:fadil.inceoglu@gmail.com).

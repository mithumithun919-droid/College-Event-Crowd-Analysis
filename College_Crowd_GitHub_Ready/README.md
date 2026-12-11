# College Event Crowd Intelligence Dashboard

A responsive analytics website with six KPIs and seven main charts, event and zone filters, and analytical insights.

## Dataset
The included `College_Event_Crowd_Cleaned.csv` contains 12,500 unique records and 23 columns. It was reconstructed from the original source records corresponding to the IDs in the 50,000-row practice dataset, with the nine analytical features added. It is a synthetic academic practice dataset, not real-time monitoring data. Risk categories are illustrative, not official safety standards. Recorded visitors are summed observations, not unique people.

## Run locally
Open `index.html` and upload the included CSV, or run `python -m http.server 8000` in this folder and open `http://localhost:8000` to enable automatic loading. Internet access is needed for external chart libraries.

## Publish with GitHub Pages
Upload the contents of this folder to the root of a public repository. In Settings → Pages, select Deploy from a branch, main, and /(root). Save. The hosted dashboard loads the included CSV automatically. Visitors can also download it or upload another compatible CSV.

## Visualizations
Zone-wise visitors, event popularity, monthly visitor trends, crowd risk, peak-hour heatmap, entry versus exit, and capacity versus visitor scatter plot.

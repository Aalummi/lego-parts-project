# LEGO – Exploring shared parts across themes

## Project description

The idea is to create an interactive network visualization showing how different LEGO themes are connected through their shared LEGO pieces and how these connections have evolved over time.

The purpose of the visualization is to explore whether LEGO themes are still as interconnected as they initially were, or if each LEGO theme is becoming its own domain within LEGO.

## Visualization

Each **node** represents a LEGO theme, such as Space, Technic or Botanical.

Each **edge** represents a connection between two themes based on their shared LEGO pieces, while the thickness of the edge represents the strength of the connection based on normalized part overlap.

## Interactive aspects

- A yearly slider allows the user to explore how the connections between themes change over time.
- Selecting an edge allows the user to see the shared pieces and their frequency, sorted from most to least frequent.
- Selecting a node allows the user to see the pieces used within that theme and their frequency, sorted from most to least frequent.
- Hovering over an edge displays the strength of the connection between the two themes.

## Dataset

The project uses the Rebrickable LEGO dataset, which contains information about LEGO sets, themes, individual pieces, quantities and release years.

https://rebrickable.com/downloads/

## Technologies

- Python
- Pandas
- NetworkX
- Plotly
- Dash
- Dash Cytoscape

# Lab5-Graphs

Interactive browser app for editing weighted graphs and studying graph algorithms step by step.

## Run locally

Open `index.html` in a modern browser. No build step or external packages are needed.

## Features

- Add, rename, move and remove vertices; add, edit and remove weighted edges.
- View the adjacency matrix and save or load graph data as JSON.
- Step through BFS, DFS, Ford–Fulkerson maximum flow, Kruskal minimum spanning tree, and Dijkstra shortest path.
- Control playback manually or use autoplay with adjustable speed.
- Switch light/dark themes and change interface text scale.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository root after pushes to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. After the first successful Actions run, the site will be available at `https://df-devo.github.io/Lab5-Graphs/`.


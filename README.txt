Shopping Budget Optimizer — Algorithm Explorer

Open index.html in a browser to run locally. No installation is required.

Features:
- Real-world problem description and motivation.
- User-editable budget and product list.
- Input validation.
- Four selectable algorithm approaches with step-by-step explanations.
- Time complexity, space complexity, and results.
- Side-by-side comparison.

Complexities:
- Brute Force: O(n * 2^n) time; O(n) auxiliary space for the current subset.
- Divide and Conquer (meet-in-the-middle): approximately O(n * 2^(n/2) + 2^(n/2) log(2^(n/2))) time; O(n * 2^(n/2)) space when storing subset indices.
- Dynamic Programming: O(nB) time and O(nB) space.
- Greedy: O(n log n) time and O(n) space; not guaranteed optimal for 0/1 Knapsack.

For GitHub Pages, upload index.html, style.css, and script.js to the repository root, then enable Pages from Settings.

# State Analyzer — State Migration

A responsive React + JavaScript dashboard for comparing game states 4124 and 4191. It includes state and alliance power averages, a minimum-power player filter with matching counts, FC-level alliance comparisons, and selectable top-10/20/50/100 player rankings.

## Run locally

1. Install Node.js (18 or newer).
2. Open a terminal in this project folder.
3. In PowerShell, run `npm.cmd install`.
4. Run `npm.cmd run dev` and open the local address Vite prints.

To create a production build, run `npm run build`. The generated site is in `dist/`.

## Import workbooks

Use **Import workbook** while the intended state is selected and choose that state's `.xlsx` file. The browser reads workbook sheets, identifies the header row, and keeps the original sheet rows for reference. This version accepts `.xlsx` files.

Both supplied workbooks are now included as bundled site data. The site starts populated with **266 player records for State 4124** and **279 for State 4191**. Subtotal/total lines in the workbooks are retained in the source-sheet copy but excluded from player rows. The alliance table groups members by the workbook's Alliance column and sums the supplied `Power (Millions)` values.

Known alliance regions are included from the supplied brief:

- State 4124: ONE — northwest; 777 — northeast; VyK — south.
- State 4191: YUM — south; THC — north; LAT — east.

The bundled records were read from the `State 4124 - Alliance Members` and `State 4191 Members` sheets. Subtotal rows such as “Total / الإجمالي” are retained as source rows and excluded from player counts. The alliance member totals and power sums come from those player records. Power values are displayed in millions. In FC comparisons, “above FC N” means strictly higher than the selected FC level; `Lv.` entries without an FC label are left out of that FC calculation.

On **Players**, filter by minimum/maximum power, FC1–FC5, alliance, or player name. The result count updates as you change filters; sorting by power, name, alliance, or level works together with the filters. Use **Clear Filters** to reset the filters while keeping the selected sort order. Power sorts as a number and displays in millions (for example, 125.5M). On **Compare states**, change the power cutoff to compare counts and average power across both states, choose one alliance from each state for a direct comparison, select an FC cutoff, and choose top 10, 20, 50, or 100 players by power.

## Editing access

On first use, set up the owner with game ID **720325835**, choose a numeric access code, and choose the maximum number of permitted IDs (the maximum includes the owner). After signing in, the owner can change the code and limit, add editor IDs, and remove them. Only signed-in, permitted IDs see the workbook import controls; everyone else can still view the dashboard. All editors use the owner-managed numeric code.

This is a browser-only prototype: the access list, code, and imported data are stored in that browser's `localStorage`, and the signed-in session is stored in `sessionStorage`. This is a basic local gate, not secure authentication; someone with access to the browser or site code can bypass it, and settings/data do not sync between devices. A deployed site that needs real protection must verify IDs and permissions on a server or database.

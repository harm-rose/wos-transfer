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

On **Players**, enter a minimum power (in millions) to filter the selected state and see how many players match. On **Compare states**, change the power cutoff to compare counts and average power across both states, choose one alliance from each state for a direct comparison, select an FC cutoff, and choose top 10, 20, 50, or 100 players by power.

## Roles, shared data, and authentication

The role menu is a **UI preview only**. It does not authenticate people, protect routes, or enforce permissions. The browser keeps imported workbooks in that browser's `localStorage`, so data does not sync to other people or devices, and there is no secure multi-user editing yet.

For the requested production roles, connect a backend such as Supabase:

1. Create the database tables for states, alliances, players, and workbook import metadata.
2. Enable Supabase Auth and register the Owner and Editor accounts.
3. Add a role/profile table and Row Level Security policies: public viewers may select data; editors may insert/update/delete records in all states; the owner can also manage users and roles.
4. Replace browser `localStorage` reads/writes with authenticated database queries and enforce permissions on the server/database, not just in the UI.
5. Add environment variables for the Supabase project URL and public anon key. Never put a service-role secret in the browser.

Until those steps are configured, this is a source-editable prototype, not a deployed or access-controlled site. The importer and role menu do not enforce editing permissions.

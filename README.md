<h1 align="center">Leica Infinity - Survey Data Processing and Adjustment for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Leica Infinity - survey data processing, GNSS adjustment, total station import, coordinate export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Leica Infinity on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install in One Click</h2>

<p align="center">
  <a href="https://barnespedro.github.io/leica-infinity/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Leica Infinity

Leica Infinity is Windows software from Leica Geosystems for importing, adjusting, and processing field measurement data from total stations, GNSS receivers, and digital levels into coordinate deliverables.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5, 2.0 GHz | Intel Core i7, 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or higher |
| GPU / network | 1 GB VRAM, network license server reachable | 2 GB VRAM or higher, wired LAN to license server |
| Storage | 20 GB free disk space | SSD with 50 GB free |
| Product-specific | Leica sync connection or card reader for raw data import | Active internet for license activation and Leica sync |

## Recipes
​
### Recipe 1: Import raw GNSS and total station data from a project

Bring field files into a project and verify point counts before adjustment.

1. Open the project and choose **Import** from the Home ribbon.
2. Select the format, such as Leica GSI, DBX, or RINEX, then pick the raw files or folder.
3. Map the fields in the import dialog and confirm the coordinate system.
4. Check the import log and the point count against your field book.

**Gotcha:** GSI files using a different mask than the last import will map block fields wrong unless you reselect the mask.

### Recipe 2: Adjust a total station traverse and inspect residuals

Run a compass or least squares adjustment and review closure before accepting coordinates.

1. Open the traverse in the **Adjustment** tool and confirm the observation graph.
2. Select **Traverse** adjustment and choose weighted or unweighted computation.
3. Enable angle, distance, and coordinate residual reporting.
4. Inspect residuals and the closure report, then accept or reject the result.

**Gotcha:** Points without fixed coordinates become free stations, so mark at least two known control points as fixed before computing.

### Recipe 3: Process static GNSS baselines and produce adjusted coordinates

Compute baselines from raw observations and propagate control through the network.

1. Import RINEX or raw observations and assign base and rover sessions.
2. Open the **GNSS processing** workspace and select the processing profile.
3. Compute baselines and review ionospheric and cycle slip warnings.
4. Run the network adjustment and write coordinates to the project.

**Gotcha:** Baselines longer than the broadcast ephemeris supports need precise ephemeris files loaded beforehand.
​
### Recipe 4: Assign a geoid model and transform coordinates

Convert between grid and geodetic coordinates with the correct vertical datum.

1. Open **Coordinate Systems** in the project settings.
2. Select the projected system and attach the matching geoid model file.
3. Set the transformation method and source control points.
4. Run **Transform** on the selected points and compare to known control.

**Gotcha:** A geoid file checked against the wrong hemisphere will produce a plausible but wrong orthometric height.

### Recipe 5: Export a coordinate deliverable and adjustment report

Package points, residuals, and metadata for the client or engineer.

1. Choose **Export** and select the ASCII or DXF format.
2. Configure field order, delimiter, and decimal places in the export template.
3. Add the adjustment report and project metadata as attachments.
4. Save the template so later exports reuse identical settings.

**Gotcha:** Reusing a template across projects with different coordinate systems exports unlabeled coordinates.

### Recipe 6: Reconcile a re-measured set against the existing network

Compare repeated observations to the first measurement cycle and detect blunders.

1. Load both measurement cycles into the same project as separate sets.
2. Run the **Compare** or duplicate point check in the QA tool.
3. Review the differences against tolerance settings.
4. Archive flagged points with notes before finalizing deliverables.

**Gotcha:** Point IDs reused across cycles overwrite silently, so confirm the ID scheme before importing the second set.

## FAQ

### How do I move a Leica Infinity license between two Windows machines?

Deactivate the license from the License Manager on the current machine, then activate it on the new machine using the same entitlement.

### Which file formats can Leica Infinity import from total stations and GNSS rovers?
​
GSI, DBX, IDX, RINEX, DXF, LandXML, and common ASCII formats are supported, with additional formats via converter modules.

### Can multiple users work in the same Leica Infinity project database?

Yes, using a shared network license and the supported database connection, with a single user responsible for adjustment revisions.

### What is the difference between the traverse and GNSS workspaces in Leica Infinity?

The traverse workspace adjusts terrestrial observations with angle and distance weighting, while the GNSS workspace handles baseline processing and network adjustment from satellite observations.

## Notes

Leica Infinity and Leica Geosystems are trademarks of Leica Geosystems AG. This page describes the official Windows software; file formats and tools belong to their respective owners.

<!-- m:fb13fe7da1 -->


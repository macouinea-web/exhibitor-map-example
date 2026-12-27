# A searchable exhibitor map from a PDF floor plan and a CSV

A fictional art fair has 32 booths. A visitor knows the name **Clay Atelier**, but the printed plan shows only booth numbers. Try searching for the name in each map. The three pages use the same numbered floor plan and different exhibitor lists.

| Assignment | Map to open | Source list | Expected result |
| --- | --- | --- | --- |
| Original | [Open the first map](https://macouinea-web.github.io/exhibitor-map-example/) | [Directory.csv](Directory.csv) | Clay Atelier at B06 |
| Two exhibitors swap | [Open the revised map](https://macouinea-web.github.io/exhibitor-map-example/Saturday.html) | [Saturday.csv](Saturday.csv) | Clay Atelier at C07 and Mode Linen at B06 |
| One exhibitor has two booths | [Open the two-booth example](https://macouinea-web.github.io/exhibitor-map-example/TwoBooths.html) | [TwoBooths.csv](TwoBooths.csv) | Two results for Clay Atelier. Select C07 or D04 separately. |

## Rehearse a booth change

[Run the free expo desk drill](https://macouinea-web.github.io/exhibitor-map-example/expo-desk.html) with a volunteer before doors open. Compare the two maps, practice updating a map without changing its link, and [print a blank handoff sheet](https://macouinea-web.github.io/exhibitor-map-example/booth-handoff.pdf). A new tab can still show a cached map. Reload the exact address on your sign and check both moved booths and one unchanged booth before directing visitors.

## Check a floor plan

**Before you buy Studio**, try copying a number from inside a booth on the original PDF. A perfect match can still point to a printed directory. Check the aisles and entrances on the full plan, then inspect every red circle. If it lands on a list, choose **Change area** and frame only the hall. If you cannot verify the pins, skip the purchase. Studio uses the same matching method.

[Booth Match Check 1.1.0](https://github.com/macouinea-web/exhibitor-map-example/releases/tag/check-v1.1.0) is the free desktop checker. Download the HTML file under Assets and open it in current desktop Chrome or Edge. It reads local files. The editor that exports these maps is sold separately.

1. Download [Hall.pdf](Hall.pdf) and a CSV above using the raw download button. Keep the leading zeros in booth IDs.
2. Select the two files and choose the booth and exhibitor columns. On this sample the entire page is safe to use. In a show guide, frame **only the hall**. A printed list beside the plan can repeat every single booth number.
3. Inspect each location. A text match can land on a legend. Scans and numbers converted to shapes will not work. Use the built-in error sample to see a duplicate booth and a missing number.
4. For multiple stands, give each booth code its own row. For two names sharing one stand, combine the names in one row. Separate different dates or halls.

### CSV column names · Français / Deutsch

**Français** — Si la ligne 2 est signalée, vérifiez les colonnes proposées. Sous **Booth number**, choisissez « N° de stand ». Sous **Exhibitor name**, choisissez « Nom de l’exposant ». Enregistrez le CSV en UTF-8. Les noms et le titre de la carte peuvent être en français. Les commandes restent en anglais.

**Deutsch** — Bei einer Meldung zu Zeile 2 prüfen Sie zuerst die Spaltenauswahl. Wählen Sie unter **Booth number** die Spalte „Standnummer“ und unter **Exhibitor name** die Spalte „Aussteller“. Speichern Sie die CSV-Datei als UTF-8. Namen und Kartentitel können auf Deutsch sein. Die Bedienelemente bleiben auf Englisch.

## Publish the visitor file

Each example is a complete static HTML page with embedded data. No build step is needed. The two alternate examples have distinct page titles so you can compare them in separate tabs.

Select a result to zoom to it. Use **Full map** to see the hall or **Reset** to clear your selection. From the search box, press **Down Arrow** for the first result, then **Tab** to move to another result and **Enter** to open it.

For an event, use a stable address on a host you control. Publish **only your reviewed visitor file**. The entire visible plan, names and booth numbers become public. Never put a private spreadsheet in a public repository.

If the assignments change, export a revised page and replace the file at the same address. Open it in a fresh browser and check both changed booths and one unchanged booth. An older tab or downloaded copy can still show the previous list. If your host caches the page, refresh that cache before sharing the update.

The examples support lookup, not reservations, route planning or live spreadsheet sync. They contain fictional assignments and are independent of any real fair.


# Load data by url

Produce your newick (`tree.nwk`) and metadata (`metadata.tsv`) files and copy them inside `DIR_SPREAD`, then on your web browser:

```
http://127.0.0.1:8080?tree=tree.nwk&metadata=metadata.tsv
```

# Load geoJSON or cooridates data

The dashboard is able to recognize `.geojson` file passed as `geo` parameter by query string:

`&geo=points.geojson`

Alternatively you can integrate in `metadata.tsv` longitute and latitude values and pass them as query string parameters in the place of geoJSON. For example, if in the `.tsv` you define `x` for longitude and `y` for latitude, just add `&longitude=x&latitude=y` in the url in this way:

`&metadata=metadata.tsv&longitude=x&latitude=y`

Using our data example:

```
http://127.0.0.1:8080?tree=/datasets/test/tree.nwk&metadata=/datasets/test/metadata.tsv&longitude=x&latitude=y
```

> **Important**
>
> If you use `longitude` and `latitude` to name coordinates in the `.tsv` file, there is no need to pass them as query string parameters, so simply use: `&metadata=metadata.tsv`

> Please note that for the longitude and latitude values, decimal points should be used as separators instead of commas.

## Using predefined country coordinates

If neither a GeoJSON file nor latitude and longitude values are provided, the application checks for a `countries` object in `app.json`, defined as follows:

```json
"countries": {
  "column": "sampling country",
  "path": "datasets/countries/countries.json",
  "latitude": "latitude",
  "longitude": "longitude"
}
```

* `column`: Specifies the metadata column containing country names.
* `path`: Defines the file path to a JSON file that maps country names to their respective coordinates.
* `latitude` and `longitude`: Define the keys used for latitude and longitude in the JSON mapping file.

The application compares values in the specified `column` against this mapping and assigns the corresponding coordinates accordingly.

# Upload files

It is possible also directly upload files by dragging them over the tree, over the initial droppable area or using load buttons provided in the UI. In this case you don't need to use parameters in the url. You can drag or load a `.nwk` file with a `.tsv` or `.xlsx` file containing metadata and optionally a `.geojson` file containing geo-spatial information: one after the other, all together, inside a folder or inside a `.zip` file.

```
my-dataset.zip
  |__ tree.nwk
  |__ metadata.tsv
  |__ points.geojson
```

Following video shows how to upload data in SPREAD.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-upload.mp4)

> **Important**
>
> When files are loaded one after the other, the .nwk file should be loaded before loading metadata or geoJson files.

> **Please note.** When files are loaded together, in a folder or in a `.zip` file, only one file for each type is allowed (a `.tsv` and an `.xlsx` are both metadata). A SPREAD session found together with other files takes precedence over them, and the other files are ignored.

A file of macros or of notes dropped on the loaded tree is imported in the respective panel.

# Metadata files

Metadata can be a `.tsv` or an `.xlsx` file, loaded in the same ways: from the url (`&metadata=metadata.xlsx`), dragged, chosen with the load buttons, in a folder or in a `.zip` file.

* **`.tsv`**: columns are always separated by tabs, commas are part of the values and of the headers.
* **`.xlsx`**: the first sheet is read, with its first row as header; other sheets are ignored, with a notice. Every value is read as text: numbers as a spreadsheet shows them, dates as `yyyy-mm-dd`, formulas as their last calculated value. Merged cells are not allowed: the file is not loaded and the cells must be split. Old Excel files (`.xls`) are not supported, save them as `.xlsx`.

A loaded metadata file replaces the current metadata: columns and rows not in the file are removed, and the metadata table follows the order of its columns. Samples are linked to the tree by the `ID` column or, without it, by the first column.

# Localized metadata

Metadata can be provided in localized variants, so that column names and values are shown in the language chosen by the user. The feature is switched on by the `metadata_localization` block of `app.json`; without it, no localized file is looked up.

Beside the default file, place a variant named after the language code and SPREAD will pick it up when a language is requested by the `lang` parameter, in the url or by changing the language from the UI:

```
metadata.tsv        <- default, always required
metadata_en.tsv
metadata_fr.tsv
metadata_it.tsv
```

```
http://127.0.0.1:8080?tree=tree.nwk&metadata=metadata.tsv&lang=it
```

If the variant is not there, the default file is loaded. A localized file must hold the same rows as the default one and the same values in the sample names column. The columns looked up by name (coordinates, `category`) and the samples of interest marker can be translated only as declared in `app.json` or in a mapping file beside the variant, while the `MST-` columns of the zooms keep their names and values: the full reference is in the [README](https://github.com/genpat-it/spread#localized-metadata).

# Save or load a SPREAD session

Dashboard allows you to save a SPREAD session, a complete JSON file including tree, metadata, map, configurations, notes and your macros. Generated JSON file can be loaded with the same drag or load by url (`?tree=tree.json`) functionalities seen previously, this is very useful if you want to save your work or share it.

When zooms are available, the session can also be saved together with the files of its zooms, as a `.zip` file that can be loaded in the same ways, without parameters in the url (see [Zooms with ReporTree](https://github.com/genpat-it/spread/wiki/Zooms-with-ReporTree)).

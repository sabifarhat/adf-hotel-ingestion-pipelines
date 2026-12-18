# Hotel data ingestion with Azure Data Factory

StayNest is a hotel booking company. Its files land in a raw folder in Azure Data Lake Storage. These pipelines copy them to a bronze folder, where the data is ready for cleaning and reporting.

![Pipeline that copies every file](screenshots/pipeline_run.png)

## How it works

```
staynest/raw                      staynest/bronze
  hotels.csv      ->  Azure   ->    hotels
  customers.csv       Data          customers
  bookings.csv        Factory       bookings
```

| Pipeline | What it does |
|---|---|
| `pl_copy_hotels` | Copies `hotels.csv`, and lists the files in the raw folder with Get Metadata |
| `pl_copy_all_raw` | Finds every file in the raw folder and copies each one, so a new file needs no change to the pipeline |

### `pl_copy_hotels`

- Renames `star_rating` to `stars`
- Adds a `load_time` column, so each row shows when it was loaded
- Stops after 10 minutes, and tries again up to 2 times if the copy fails

### `pl_copy_all_raw`

1. **Get Metadata** lists the files in the raw folder (`childItems`)
2. **ForEach** goes through that list
3. **Copy data** copies one file at a time. The file name is passed to the dataset as a parameter: `@item().name`

One dataset with a parameter is used for all the files, so there is no need for a separate dataset for each one.

## Proof of the runs

**`pl_copy_hotels`: both activities succeeded**

![Run of pl_copy_hotels](screenshots/hotels_run.png)

**Get Metadata found the files in the raw folder**

![Get Metadata output](screenshots/get_metadata_output.png)

**The files in the bronze folder**

![Bronze folder](screenshots/bronze_folder.png)

`hotels.txt` comes from `pl_copy_hotels` and has the `stars` and `load_time` columns. The three `.csv` files come from `pl_copy_all_raw` and are straight copies.

The run of `pl_copy_all_raw` is at the top of this page: one Get Metadata, one ForEach, and three copies, one for each file.

## What is in this repo

| Folder | Contents |
|---|---|
| `pipeline` | The two pipelines |
| `dataset` | Source, sink, raw folder, and the source with a file name parameter |
| `linkedService` | The connection to the storage account |
| `factory` | Data Factory settings |
| `screenshots` | Pictures of the runs |

Data Factory saves these JSON files to GitHub itself. Each saved change becomes a commit.

## How to run it

1. Create a Data Factory and connect it to a copy of this repo
2. Point the linked service `LS_ADLS` to your own storage account
3. Create a container called `staynest` with the folders `raw` and `bronze`, and upload the CSV files to `raw`
4. Open `pl_copy_all_raw` and click **Debug**

## Tools

Azure Data Factory, Azure Data Lake Storage Gen2, GitHub

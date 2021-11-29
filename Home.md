# Scope of OCMSlooksy
OCMSlooksy is a RShiny app dedicated for exploration of 16S rRNA gene data in microbiome research. This app was made by the Oxford Centre for Microbiome Studies with the intention that collaborators can have a look-see at their microbiome data in an accessible and interactive way. The app does not process raw sequence data. Rather, it focuses on data analysis downstream of sequence processing pipelines, such as [Dada2](https://benjjneb.github.io/dada2/tutorial.html). In particular, OCMSlooksy is an extension of [OCMS_16S](https://ocms-16s.readthedocs.io/en/latest/), a 16S sequence processing pipeline that runs Dada2 as a [cgat-core](https://cgat-core.readthedocs.io/en/latest/) pipeline. OCMS 16S generates a SQLite database that is used as the input for OCMSlooksy. 16S data generated from other 16S sequence processing pipelines can still be analysed with OCMSlooksy, using the [`OCMSlooksy::create_db`](#preparing-input-data-prepareinput) function.

[[https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/workflow.png|alt=workflow]]

# Installing OCMSlooksy
OCMSlooksy is an R package that contains the app and several helper functions that help prepare input files required for the app. The OCMSlooksy R package can be installed from the [OCMS github](https://github.com/OxfordCMS/OCMSlooksy) by running the following code in R:

```
# download and install package
devtools::install_github("https://github.com/OxfordCMS/OCMSlooksy",
                         build_vignettes = TRUE)
			 # load OCMSlooksy package
			 library(OCMSlooksy)
```

# Preparing Input Data
The app requires two input files: a SQLite database file and a metadata file. Both of these files have specific formatting requirements, which are detailed in this section.

## From OCMS 16S
The OCMS 16S output database would have been specified in the pipeline config file (`pipeline.yml`). The database is a SQLite database file and can be directly used as the input into OCMSlooksy.

## From count and taxonomy tables

The OCMSlooksy package includes several functions that facilitate preparing input data for the app. The `create_db()` function creates a SQLite database file from tab-delimited or comma-delimited files and configures the database such that it can be used as the input file for the OCMSlooksy app.

`create_db` has 5 arguments:

* `counts` -- file or dataframe of feature (ASV or OTU) counts for each sample
* `taxonomy` -- file or dataframe of feature taxonomy classifications
* `outdir` -- directory where database will be saved
* `db_name` -- name of database. Default `db_name = "OCMSlooksy.db"`
* `fromfile` -- Are count and taxonomy tables supplied as files (`fromfile=TRUE`) or as R dataframes (`fromfile=FALSE`)

Example code to make database file from count and taxonomy table files:

```
# not run
create_db(counts = 'my_count_table.tsv',
          taxonomy = 'my_taxonomy_table.tsv',
	            outdir = '/path/to/output/directory',
		              db_name = 'mydatabase.db',
			                fromfile = TRUE)
```

`create_db` requires two tables: a count table which contains features (ASVs or OTUs) for each sample, and a taxonomy table which contains the taxonomy classification associated with features found in the count table. 16S rRNA gene sequence processing pipelines vary in the format of their outputs, but most provide a tab-delimitted or comma-delimited spreadsheet containing this information. You will need to re-format (or create a new file) such that the count and taxonomy tables conform to the following requirements:

 count table requirements:

 * samples in columns and features (ASVs or OTUs) in rows
  * first column should contain feature identities under the heading `featureID` (column name is case sensitive)
   * feature IDs must be unique

 Example count table:

[[https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/examplecount.png|alt="example count"]]

 taxonomy table requirements:

 * contains taxonomy classifications that correspond to features in count table
  * first column contains feature IDs under the heading `featureID`
   * Must contain the columns `featureID`, `sequence`,
      `Kingdom`, `Phylum`, `Class`, `Order`, `Family`,
         `Genus`, `Species`, `Taxon`. Column names are case-sensitive.
	  * if `sequence` for a feature is not known, you can leave the column empty
	   * if `species` for a feature is not known or is not classified, set species to `NA`. The same rule applies other taxonomy levels.
	    * `Taxon` contains classifications at all taxonomic levels, separated by a semicolon. Taxonomy names can be pre-pended with the initial of the taxonomy level but it is not necessary.
	     (e.g. k__Bacteria;p__Firmicutes;c__Clostridia;o__Clostridiales;f__Ruminococcaceae;g__Faecalibacterium;s__NA")

Example taxonomy table:

[[https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/exampletaxonomy.png|alt="example taxonomy"]]

The count and taxonomy tables can be supplied as .tsv or .csv files by setting `fromfile = TRUE` (default). Alternatively, if count and taxonomy tables are already in R, set `fromfile = FALSE` and supply dataframes to the `counts` and `taxonomy` arguments, respectively.


Example code to make database file from count and taxonomy tables already in R as `dataframe`'s

[[https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/exampledataframe.png|alt="example dataframe"]]

```{r example-createdb3, echo=TRUE, eval=FALSE}
# not run
create_db(counts = my_count_table,
          taxonomy = my_taxonomy_table,
          outdir = '/path/to/output/directory',
          db_name = 'mydatabase.db',
          fromfile = FALSE)
```

## Preparing metadata file
The second input file required by OCMSlooksy is a metadata file that contains sample specific details (i.e. group, treatment, replicate number, etc.). The formatting requirements for the metadata file is as follows:

* samples in rows and metadata variables in columns
* samples are identifiers are unique and match those in the database
* samples are listed in a column called `sampleID` (column name is case sensitive)
* column names do not contain special characters and do not start with a number. Spaces and dashes (`-`) are automatically replaced with underscores (`_`) within the app.

Example metadata file:

[[https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/examplemetadata.png|alt="example metadata"]]

Metadata files can be manually created in a spreadsheet and saved as a .csv or .tsv file. Alternatively, the `metfile_init` function initiates a metadata file from the database file or a tab-delimited count table file. This function reads your database file and creates a bare-bones metadata file that you can add to.

`metfile_init` contains 5 arguments:

* `db_file` -- SQLite database file used as OCMSlooksy app input. Set to `FALSE` to use a count table in a tab-delimited file
* `out_dir` -- output directory where initiated metadata file will be saved. Default `NULL` means output not written to file but returns a dataframe.
* `ref_table` -- name of table in database from which sampleID are generated. default `NULL`. When `NULL`, assumes table is `merged_abundance_id` which is the count table produced from the ocms_16s dada2 pipeline or produced from `create_db`. When initiating the metadata file from a count table, set `db_file`
   to `FALSE` and count table is supplied in `ref_table` as a tab-delimited file. The count table file supplied has the same requirements as `counts` count table in `create_db` 
* `id_orient` -- indicates orientation of sample IDs. default 'col' indicates
   samples are in columns. 'row' indicates samples are in rows and
   sample IDs are in the first column
* `dummy` -- default NULL. when string supplied, adds a dummy column of NAs with the string as the column name.

Example code to initiate metadata file from database:

```
# not run
metfile_init(db_file = 'mydatabase.db',
             out_dir = '/path/to/output/directory',
             ref_table = NULL,
             id_orient = 'col',
             dummy = 'treatment')
```

Example code to initiate metadata file from count table file:
```
# not run
metfile_init(db_file = FALSE,
             out_dir = '/path/to/output/directory',
             ref_table = 'my_count_table.tsv',
             id_orient = 'col',
             dummy = 'treatment')
```

Setting the `dummy=treatment` means the metadata file initiated will have a column of `sampleID` and an empty column of `treatment`. This is, of course, optional and is there to demonstrate how the metadata file can be populated with associated variables.

# Launching the OCMSlooksy app
The app is launched from within R. To start the app, write the following command in the R console:

```
OCMSlooksy::run_app()
```

The app will launch in your browser (you don't need internet access to run the app) so you may have change your browser settings to allow pop-up windows if pop-ups are disabled.

![Figure 1. Intro](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/intro.png)

# Navigating the OCMSlooksy app

## Data Preparation and Analysis Modules
Different types of data analysis are organized into "analysis modules" to reflect the type of analysis being conducted. Once your data set is uploaded, you can work your way through the tabs laid out horizontally across the top. If your data set was processed with OCMS 16S, the sequence processing steps applied in the pipeline is summarized in the [QC Report](#QCReport) tab. 

Next, you must select the samples you would like to analyze in the [Filter Samples](#FilterSample) tab before proceeding with the analysis modules. Analysis modules are listed in a dropdown menu from the [Analysis Module](#AnalysisModule) tab. Modules typically include several data preparation steps that are necessary to prepare your data for the analyses conducted in a given module. A data module may contain one or several different analyses. Data preparation steps are listed in the side bar on the left hand side of the screen, and you progress through the steps in a top-down order. Once data preparation has been completed, the analyses within a module can be completed in any order.

## Interactive Plots
All figures in the app are interactive. Some tips on interacting with figures are:

* hover over data points to see the data values
* zoom in to a figure section by clicking and dragging over that portion of the figure
* double click a legend item to only show that item on the plot/hide all other items on the plot; single click hidden items to add the to the plot
* single click a legend item to hide one item at a time; single click a hidden legend item to unhide that item

Plots are made interactive using `plotly`. As such, there are plot interaction tools that appear in the top right corner of a plot when you over over it. You can toggle the different tools on/off to take advantage of their functionality. 

![Figure 2A. Interactive plots](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/interactiveplots.png)

Descriptions of each tool in the tool bar in Figure 2C can be found [on the plotly website](https://plotly.com/chart-studio-help/getting-to-know-the-plotly-modebar/). Briefly, in order from left to right:

* downloads figure as displayed
* select to zoom
* pan across figure
* rectangle select region
* free-form select region
* zoom in
* zoom out
* autoscale axes to zoom plot to include all viewable data
* reset axes
* toggle spike lines -- draws horizontal and vertical lines from cursor to axes
* display data values when hovering over data point
* displays data for all points with the same x-value
* plotly logo links to plotly website


### Downloading Figures
All plots have a save icon (<img src="img/save-solid.svg" width="15" height="15">) that contains a drop-down menu of the different ways the plot can be downloaded.

![Figure 2B. Saving plots](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/saveplot.png)

* "Original plot" downloads the static figure as a .png file. Note this defaults to 5in x 7in so large figures may looked squished
* "Interactive plot" downloads the interactive figure as a .html file.
* "Plot data" downloads the data used to generate the plot as a .csv file. This may be useful if you wish to recreate the plot yourself in R or using other software.
* "RDS" downloads the plot as an R object in the form of an .RDS file. In most cases, this is a `ggplot` object, while heatmaps are saved as an object of class `heatmapr` from the R package `heatmaply`. This is is useful if you wish to modify the plot in R.
* "All" downloads "Original plot," "Interactive Plot," "Plot data," and "RDS" in a .zip file.

Note: Given constraints with the `heatmaply` package used to generate interactive heatmaps, you cannot download heatmaps shown in the app as static figures. You can, however, take advantage of the `plotly` functions that appear in the top right corner when you hover over a figure. More details on this in the ["Interactive Plots"](#interactiveplots) section.

## Interactive Tables
Most tables in the app are interactive such that they are searchable. A search bar in the top right corner of each table. This allows you to search the entire contents of the table. Some tables have search bars under each column, which allows you to search the table by columns values. Tables are paginated, showing the number of total entries (bottom left corner) and number of pages in the table (bottom right corner). You can control the number of rows to show on each page the "show entries" drop-down list in the top left corner of the table.

Some tables allow you to select rows. In those cases, you can select multiple consecutive rows at once by clicking the first row, hold down shift, then click the last row. You can deselect any row by clicking on the selected row. 

![Figure 3. Saving and interacting with tables](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/savetable.png)

### Downloading Tables
All tables shown in the app are downloadable via the "copy" and "csv" buttons in the top left corner of the table. The "copy" button copies the entire table to your clipboard, while the "csv" button allows you to save to your computer. 

## Downloading reports
Each analysis module produces a report in the form of a downloadable pdf or html file. The report will include parameters applied in the analysis and tables and figures generated in the task.

# Import Data

Details on data files to upload and their required formatting are provided in the [Preparing Input Data](#PrepareInput) section.

Click 'Browse' to select the database file and metadata file from your computer. Once data has been uploaded, click the 'Launch Dataset' button. Alternatively, you can use the example dataset that accompanies the app.

![Figure 4A. Import Data](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/import1.png){width=100%}

Once the uploaded data is validated, previews of the metadata, count data, and taxonomy data will become available in the side bar.

![Figure 4B. Import Data](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/import2.png){width=100%}

# QC Report {#QCReport}

If ocms_16s pipeline was used to process your reads, a quality control report will be available. This report outlines all the processing steps that were applied to the raw sequence data and summarizes the pipeline parameters applied throughout.

![Figure 5. QC report](https://github.com/OxfordCMS/OCMSlooksy/blob/main/vignettes/screenshots/QCreport.png){width=100%}

# Filter Samples {#FilterSample}

This step allows you to specify which samples will be used in all subsequent analysis modules. Broadly, you may want to drop samples for one of two reasons. One reason is that the QC report revealed that some of the samples did not sequence successfully (you got reads, but they were filtered out during sequence processing or most of the sequences in that sample failed to be classified). Another reason to filter samples is because the research question to be pursued in downstream analysis is only applicable to a subset of samples.

Filtering samples is not mandatory, and you can choose to continue analysis with all samples by choosing "Use all samples" and clicking the "Filter samples" button. Otherwise, you can filter samples by choosing "Include select samples" or "Exclude select samples," which ever is more convenient. This brings up a table from which individual samples can be selected, or you can select a block of samples by clicking the first sample then holding down `shift` while clicking the last sample. You can also use the column filters or the search bar in the top right corner to customize which samples are shown in the table. When the desired samples have selected, click the "Filter sample" button.

You can always use the <img src="img/udo-alt-solid.svg" width="15" height="15> button to reset your selection and clear any previous filtering applied.
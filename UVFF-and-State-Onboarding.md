Reggie aims to convert disparate state registration files into an interoperable format: the Universal Voter File Format or UVFF. A UVFF file is a single gzipped csv with one row per voter. Below we outline the specifications for such a file, with the intention that all future additions to Reggie will follow these guidelines and that states which are already included will eventually be updated to be faithful to the guidelines. Deviations from the guidelines among existing states are almost exclusively in how the voter history is encoded and we are actively working to rectify these differences.

# Adding a New State

While the structure of the registration data vary widely from state to state and may sometimes change format under our feet, a core goal of voteshield is to maintain a stable and well maintained state voter registration data ingestion infrastructure. We will do this by adhering to the following guidelines:
1. **Support testing for ALL states**
2. **Find commonalities between file types and avoid duplicated work; each state we add should take less time than the last.**
3. **Don't plan ahead too much; if it seems excessively difficult or verbose to write state-agnostic code for a part of the pipeline then it probably is not a good idea.**

## Write Your Configuration (.yaml) File
The initial configuration step for a new state is composing a `"<state>.yaml"` file. This file contains the particulars of the database tables for that state, including column names and types. Critically it includes a number of fields that are present in every config file:

  - date_format
  - primary_locale_identifier (this is typically county)
  - numeric_primary_locale
  - party_identifier
  - birthday_identifier
  - voter_id
  - voter_status
  - voter_status_active
  - voter_status_inactive
  - democratic_party
  - republican_party
  - no_party_affiliation

which contain column names or values that must be referenced for each state. For example, we must show trend lines for each state by party, therefore how each party is written and the name of the column it resides in must be specified for each state. The best strategy for writing your config file is to have (part of) a raw file open in excel as well as a working config file on hand and adapt it to the relevant state.

### Things to Keep in Mind
* Be careful about which fields get defined as ints.
  * It is safest to define fields that should be numbers as “int” instead of “text”, to ensure they get coerced to numerics automatically. Fields like “house number”, “apartment number”, “phone number”, “zip code” should usually be defined as “int”.
  * Some fields can look like ints in some subset of the data, but be alphanumeric in other places. Fields like “ward” and “precinct” often seem to be like this. These should be defined as “text” in the yaml, but then added to coerce_numeric as “extra_cols” in the preprocessing function.

* We should standardize on naming conventions for the generated history columns:
  * sparse_history: sparse array
    * When possible ordered by date (ascending)
    * If not, ordered by frequency (descending - intuitive)
  * all_history: list of unique election identifying strings (matching the sparse array), this is possibly a concatenation of election date and election name or election type
  * votetype_history: list of codes indicating voting method (matching the sparse array)
  * party_history: list of codes indicating the party affiliation of the voter (matching the sparse array)
  * if there is any other data specific to each vote in a voter's history, it should be preserved and included in it's own sparse history array, labeled appropriately with whatever kind of data it is, e.g. <data_type>_history
  * Example:
    * sparse_history: [1, 3, 7]
    * all_history: ['primary_20161006', 'general_2008', 'local_5/4/04']
    * votetype_history: ['PP', 'A', 'P']
    * party_history: ['R', 'R', 'NP']
    * precinct_history: ['12', '67', '12'] (e.g. maybe this is the precinct where the vote took place
  * These history columns are accompanied by meta data (stored as a json file "meta" along with the processed file) specifying:
    * array_encoding: a dict of election names and properties, specifically the properties are:
      * index of the sparse array,
      * count = # of voters who voted in this election,
      * date = explicit extracted date string in a **standard format, mm/dd/YYYY** - note that this date format is different from the more standard date format YYYY-mm-dd that is expected in all date columns of the processed file, such as birthdate, registration date, etc.)
      * example of an array_encoding = {'general_20161107': {index: 0, count: 59892, date: 11/07/2016}, 'primary_20161006': {index: 1, count: 23882, date: 10/06/2016}, ...}
    * array_decoding: a list of the election codes ordered as they are indexed in the sparse arrays
      * example of an array_decoding = ['general20161107', 'primary_20161006', 'general_2008', ...]

* Check that the actual file data matches the status or other codes before putting them in the yaml (e.g. in NY the key file had codes that were never used in the data). You might also need to look beyond the small test files to figure out all the real codes used in the data.
* Only bother defining a small number of parties, the ones that you might want to look at specifically later.

## Generate Test Files
_Guideline 1_ means that we must be able to test the entire pipeline (on real data) for a given state quickly. The raw registrations files or file bundles, however, are often upwards of 1GB compressed. Therefore we must devise a way to create miniaturized versions of the raw files and we must do it for two separate files, so we can compare them against one another when testing the `insert_processed_file` part of the pipeline. For some states this is easy - if the files are by county, simply take the 2 smallest counties, make them smaller, and discard the other files. But in other instances it is much more difficult to create a faithful but tiny version of the original files. In either case there are certain qualities that we would like to preserve between the actual files and the test files.
- file multiplicity
- county multiplicity
- diversity of records 

In addition, we would like there to be a realistic number of common voters between the two generated files, to mirror the actual process as closely as possible.

This code resides in `/src/file_downloads.py` in the `TestFileBuilder` class.

## Write State Specific Pre-Processing Logic
Most of the state specific pipeline logic lies in `src/download.py` in the `Preprocessor` class. The main objective is to coerce each raw file (or set of files) into a single gzipped csv file to be used later. While each of these processed files have different column names depending on the state, they are all csvs with metadata stored at the tail of the file as commented (using `#`) json. They also come with the assurance that _all_ temporal columns will be stored in the format `YYYY-MM-DD` or `YYYY-MM-DD hh:mm:ss` so they are easily converted to datetimes by pandas and consequently easily stored as a `timestamp` or `date` in postgres. Lastly these files generally should contain a list field called 'all_history' with each voters voting activity, if provided by the state.

### Things to Keep in Mind
* Always use coerce_numeric. Make sure to also add any text/varchar fields that could possibly take numeric values in the “extra_cols” argument. Do this for fields that can be numeric but aren’t always: ward, precinct, split, some address fields, etc. If this isn’t done, it can lead to spurious diffs between numeric values (e.g. “01” => “1.0” being put into the db as a difference).
  * For example (in a state where many numeric fields were erroneously defined as text in the yaml), you might do:
**main_df = self.config.coerce_numeric(main_df, extra_cols=[**
**"House Number", "Unit Number", "Residential ZipCode",**
**"Mailing ZipCode", "Precinct", "Precinct Name", "Ward", "Split", "Township"])**
  * After inserting a file (in the real DB), you can check the database to see if this problem is happening for any fields by running this query:
**select change_type, count(\*) from <state>.modifications where pre_value ~E'^[0-9]+[.]?[0-9]\*$' and post_value ~E'^[0-9]+[.]?[0-9]\*$' and (pre_value::float = post_value::float) group by change_type;**
    * If this query returns anything, it means that those change_type fields (with their capitalization as found in the yaml) need to be added to coerce_numeric as extra_cols, before you process any more files.
* Use coerce_strings if there are bad encodings in text data (e.g. non utf-8)
* For particularly large files, you might need to delete temporary files on disk as you go, not wait for clean up at the end.

## The Pipeline
The pipeline is separated into two phases: The `process_raw_file` phase, and the `insert_processed_file` phase. For every new state, changes may need to be made in any phase, but the objective is to localize the state specific code in the `process_raw_file` section of the pipeline.

## Locale Dictionary
You will also need to create a json dictionary mapping pretty-printed display names to the text or numeric id of each primary locale in our database.

For example: [ { "name": "Adams", "id": "adams" }, ...] or [ { "name": "Adams", "id": "1" }, ...]

This file needs to be added in 2 locations:
* frontend repo - "frontend/src/data/<counties/jurisdictions>/<state_abbreviation>.json"
* backend repo - "Inspector/src/configs/primary_locale_names/<state_name>.json"

## State Onboarding - Timeline
1. get test file set up:
    * Make them very small (2mb or smaller)
    * Get 2-3 small counties or sample 
2. get yaml set up:
    * See above for notes
3 Work on preprocessing: 
    * Download.py 
    * Testing via process raw file tests
4. Work on ingestion
    * Ingest raw file tests
5. Populate local database 
6. Pass all the tests 
    * For this state
    * For all states
7. Front-end integration
    * Make branch in frontend: `state/<state>`
        * Generate file in frontend/src/data/ for state (frontend analog to yaml - but this is .js file)
        * Add state to viewable and uploadable in config.js
        * If step 8 already done set apiEndpoint to “/”, otherwise use “http://localhost:8000” 
    * Local hands-on testing
        * Trend tool
        * Table
        * Detail view (upcoming)
8. Begin processing of full-size files in AWS batch
    * Process all 
    * Deal with any new bugs / conflicts with other states
9. Submit pull request
10. Merge accepted pull request
11. Keep an eye on performance of ETL following the merge - usually there are other bugs which appear at this stage (1 week)

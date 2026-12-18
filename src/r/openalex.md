---
title: "OpenAlex API in R"
output: 
  html_document:
    keep_md: true
---



# OpenAlex API in R

by Nick Peinitz 


<div class="rmd-btn-wrapper">
  <a class="rmd-btn"
     href="https://github.com/UA-Libraries-Research-Data-Services/UALIB_ScholarlyAPI_Cookbook/blob/main/rmarkdown/openalex.Rmd"
     target="_blank"
     rel="noreferrer">
    View RMarkdown File
  </a>
</div>

Please see the following resources for more information on API usage:
- Documentation
    - <a href="https://openalex.org/" target="_blank">OpenAlex</a>
    - <a href="https://developers.openalex.org/" target="_blank">OpenAlex API Documentation</a>
    - <a href="https://developers.openalex.org/guides/authentication" target="_blank">OpenAlex API Authentication & Pricing</a>
- Terms
    - <a href="https://openalex.org/OpenAlex_termsofservice.pdf" target="_blank">OpenAlex Terms of Service</a>
- Data Reuse
    - <a href="https://developers.openalex.org/#why-openalex" target="_blank">OpenAlex License</a>: The OpenAlex dataset is free under <a href="https://creativecommons.org/publicdomain/zero/1.0/" target="_blank">CC0 license</a>.


_**NOTE:**_ Please see access details and rate limit requests for this API in the official documentation.

*These recipe examples were tested on September 23, 2026.*


## Setup

### Import Libraries

The following external libraries need to be installed into your environment to run the code examples in this tutorial:


- <a href="https://cran.r-project.org/web/packages/httr2/index.html" target="_blank">httr2:
  Perform HTTP Requests and Process the Responses</a>
- <a href="https://cran.r-project.org/web/packages/dotenv/index.html" target="_blank">dotenv: Load Environment Variables from a .env File</a>
- <a href="https://cran.r-project.org/web/packages/dplyr/index.html" target="_blank">dplyr:
  A Grammar of Data Manipulation</a>
- <a href="https://cran.r-project.org/ges/jsonlite/index.html" target="_blank">jsonlite:
  A Simple and Robust JSON Parser and Generator for R</a>
- <a href="https://cran.r-project.org/web/packages/ggplot2/index.html" target="_blank">ggplot2:
  Create Elegant Data Visualisations Using the Grammar of Graphics</a>





We import the libraries used in this tutorial below:


``` r
library(httr2)
library(dotenv)
library(dplyr)
library(jsonlite)
library(ggplot2)
```

### Import API Key

An API key is required to access the OpenAlex API. Please see the <a href="https://developers.openalex.org/guides/authentication" target="_blank">Authentication & Pricing page</a> for instructions on how to obtain one.

We keep our API key in a separate file, a `.env` file, and use the `dotenv` library to access it. If you use this method, create a file named `.env` in the same directory as this file and add the following line to it:

```text
OPENALEX_API_KEY=PUT_YOUR_API_KEY_HERE
```


``` r
load_dot_env()
API_KEY <- Sys.getenv("OPENALEX_API_KEY")
if (API_KEY == "") {
    message("API key not found. Please set 'OPENALEX_API_KEY' in your .env file.")
}
```

### OpenAlex Snapshot

OpenAlex also offers a database download that is updated monthly. This option may be more useful than the API when working with larger datasets and when up-to-date data is unimportant.

For more information, visit <a href="https://docs.openalex.org/download-all-data/openalex-snapshot" target="_blank">OpenAlex Snapshot</a>.



## 1. Simple Queries
The OpenAlex API has a `works` endpoint that can be used to search for works using a query. In this example, we’ll consider several different queries. More information on search queries can be found <a href="https://docs.openalex.org/how-to-use-the-api/get-lists-of-entities/search-entities" target="_blank">OpenAlex Search </a>.


### Simple Title Query

This first example will search for the term “geography”:

``` r
BASE_URL <- "https://api.openalex.org/"
endpoint <- "works"
filters <- 'title.search:"geography"'
geography_data <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        filter = filters,
                        api_key = API_KEY
                ) |>
                req_perform()

geography_data_json <- resp_body_json(geography_data)
# Display resulting metadata
geography_data_json$meta
```
``` text
$count
[1] 294362

$db_response_time_ms
[1] 15

$page
[1] 1

$per_page
[1] 25

$groups_count
NULL

$x_query
$x_query$oql
[1] "get works where title has (stemmed \"geography\")"

$x_query$oqo
$x_query$oqo$get_rows
[1] "works"

$x_query$oqo$filter_rows
$x_query$oqo$filter_rows[[1]]
$x_query$oqo$filter_rows[[1]]$column_id
[1] "display_name.search"

$x_query$oqo$filter_rows[[1]]$value
[1] "\"geography\""

$x_query$oqo$filter_rows[[1]]$operator
[1] "has"




$x_query$url
[1] "/works?filter=display_name.search:%22geography%22"


$cost_usd
[1] 0.001

```


It’s also important to note that the data returned by this API request is just the first page of size 25. That means that in order to obtain the data for all works in `data_retrieved['results']`, we must page through this data.

Each work obtained in the query will have the following structure:

```r
str(geography_data_json$results[[1]], max.level = 1)
```

```
Show in New Window
$count
[1] 294362

$db_response_time_ms
[1] 15

$page
[1] 1

$per_page
[1] 25

$groups_count
NULL

$x_query
$x_query$oql
[1] "get works where title has (stemmed \"geography\")"

$x_query$oqo
$x_query$oqo$get_rows
[1] "works"

$x_query$oqo$filter_rows
$x_query$oqo$filter_rows[[1]]
$x_query$oqo$filter_rows[[1]]$column_id
[1] "display_name.search"

$x_query$oqo$filter_rows[[1]]$value
[1] "\"geography\""

$x_query$oqo$filter_rows[[1]]$operator
[1] "has"




$x_query$url
[1] "/works?filter=display_name.search:%22geography%22"


$cost_usd
[1] 0.001

Show in New Window
List of 52
 $ id                                  : chr "https://openalex.org/W2312800687"
 $ doi                                 : chr "https://doi.org/10.2307/3060126"
 $ title                               : chr "Feminism and Geography: The Limits of Geographical Knowledge"
 $ display_name                        : chr "Feminism and Geography: The Limits of Geographical Knowledge"
 $ relevance_score                     : num 16.5
 $ publication_year                    : int 1994
 $ publication_date                    : chr "1994-07-01"
 $ ids                                 :List of 3
 $ language                            : chr "en"
 $ primary_location                    :List of 13
 $ type                                : chr "article"
 $ indexed_in                          :List of 1
 $ open_access                         :List of 4
 $ authorships                         :List of 2
 $ institutions                        : list()
 $ countries_distinct_count            : int 0
 $ institutions_distinct_count         : int 0
 $ corresponding_author_ids            : list()
 $ corresponding_institution_ids       : list()
 $ apc_list                            :List of 3
 $ apc_paid                            : NULL
 $ fwci                                : num 84.9
 $ has_fulltext                        : logi FALSE
 $ cited_by_count                      : int 1055
 $ citation_normalized_percentile      :List of 3
 $ cited_by_percentile_year            :List of 2
 $ biblio                              :List of 4
 $ is_retracted                        : logi FALSE
 $ is_paratext                         : logi FALSE
 $ is_xpac                             : logi FALSE
 $ primary_topic                       :List of 6
 $ topics                              :List of 3
 $ keywords                            :List of 6
 $ concepts                            :List of 6
 $ mesh                                : list()
 $ locations_count                     : int 1
 $ locations                           :List of 1
 $ best_oa_location                    : NULL
 $ sustainable_development_goals       :List of 1
 $ sustainable_development_goals_aurora:List of 1
 $ study_designs                       : list()
 $ awards                              : list()
 $ funders                             : list()
 $ has_content                         :List of 2
 $ content_urls                        : NULL
 $ referenced_works_count              : int 0
 $ referenced_works                    : list()
 $ related_works                       :List of 10
 $ abstract_inverted_index             : NULL
 $ counts_by_year                      :List of 13
 $ updated_date                        : chr "2026-09-25T08:18:29.962427"
 $ created_date                        : chr "2025-10-10T00:00:00"
```
### Index Out Query Results

Now that we’ve obtained some data from the API, we can index out some of data from this query:

``` r
geography_data_json$results[[3]]$doi
```
```
[1] "https://doi.org/10.2307/622838"
```

``` r
geography_data_json$results[[3]]$title
```
```
[1] "Feminism and Geography: The Limits of Geographical Knowledge"
```

``` r
geography_data_json$results[[3]]$authorships[[1]]$institutions[[1]]
```

``` r
for (work in geography_data_json$results[1:10])
{
    cat(work$title, "\n")
}
```


### Query with Boolean Logic

The API also allows us to use boolean operators AND, OR, and NOT (must be capitalized) when querying for works. This example searches for works whose abstracts contain “simulation” and “chemistry” and not “medicine” or “energy”:

``` r
endpoint <- "works"
filters <- 'abstract.search:("simulation" AND "chemistry") NOT ("medicine" OR "energy")'
data <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        filter = filters,
                        api_key = API_KEY
                ) |>
                req_perform()

data_json <- resp_body_json(data)
# Display resulting metadata
data_json$meta
```


## 2. Retrieve Publications from an Institution

The OpenAlex API provides several ways to find the works published through an institution. In this tutorial, we’ll look at how to achieve this by searching with an ROR ID and an OpenAlex ID.

### Search Using an ROR Identifier

The OpenAlex API allows us to access the publications from an institution through its ROR ID. To find the ROR ID for an institution, we can search for the institution using the <a href="https://ror.org/" target="_blank">ROR search page</a>.

_To see how to programmatically obtain ROR IDs for institutions, please see our <a href="https://ua-libraries-research-data-services.github.io/UALIB_ScholarlyAPI_Cookbook/overview/ror.html" target="_blank">Research Organization Registry cookbook tutorials</a>._

In this example, we’ll look at the University of Alabama, which has the ROR identifier of <a href="https://ror.org/03xrrjk67" target="_blank">https://ror.org/03xrrjk67</a>.

``` r
ua_ror <- "https://ror.org/03xrrjk67"
endpoint <- "works"
filters <- paste0("institutions.ror:", ua_ror)
ua_data <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        filter = filters,
                        api_key = API_KEY
                ) |>
                req_perform()

ua_data_json <- resp_body_json(ua_data)
# Display resulting metadata
ua_data_json$meta
```


### Search Using an OpenAlex ID

To find the OpenAlex ID of an institution, we’ll first perform an institution search:

``` r
endpoint <- "institutions"
search <- "University of Alabama"
institutions_search_results <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        search = search,
                        api_key = API_KEY
                ) |>
                req_perform()

institutions_search_results_json <- resp_body_json(institutions_search_results)
# Display resulting metadata
institutions_search_results_json$meta
```

``` r
str(institutions_search_results_json$results[[1]], max.level = 1)
```

``` r
for (institution in institutions_search_results_json$results)
{
    print(paste0(institution$display_name, ": ", institution$id))
}
```

As we can see above, the OpenAlex ID for the University of Alabama is <a href="https://openalex.org/I17301866" target="_blank">https://openalex.org/I17301866</a> or just “I17301866”.

``` r
ua_openalex_id <- "I17301866"
endpoint <- "works"
filters <- paste0("institutions.id:", ua_openalex_id)
ua_data <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        filter = filters,
                        api_key = API_KEY
                ) |>
                req_perform()

ua_data_json <- resp_body_json(ua_data)
# Display resulting metadata
ua_data_json$meta
```

As we can see from the `count` in the metadata, these two approaches found the same number of publications.


## 3. Page through the Results of a Query

In the examples above, we have only retrieved the first page of results for a query. If we wish to obtain all of the data for an institution, we must page through the results. Paging is used in the example below to obtain all of the publications by UA in the OpenAlex database:

``` r
# Parameters for obtaining UA publications
endpoint <- "works"
filters <- "institutions.id:I17301866"

# The cursor to the next page is given in the metadata of the response
# To get the first page, we set the cursor parameter to '*'
cursor <- "*"
page_size <- 200

ua_articles <- list()

# When the end of the results has been reached, the 'next_cursor' variable will be null
# This while loop iterates through all pages of the results

while (!is.null(cursor) && nzchar(cursor))
{
    page_data <- request(paste0(BASE_URL, endpoint)) |>
                    req_url_query(
                        filter = filters,
                        cursor = cursor,
                        per_page = page_size,
                        api_key = API_KEY
                ) |>
                req_perform()

    page_data_json <- resp_body_json(page_data)

    # Set cursor to the next page
    cursor <- page_data_json$meta$next_cursor

    # Add results to the ua_articles list
    ua_articles <- c(ua_articles, page_data_json$results)

    # Wait 0.2 seconds between requests to follow OpenAlex's rate limit
    Sys.sleep(0.2)
}

# Display number of UA articles in database
length(ua_articles)
```

```text
[1] 73360
```


### Plot UA Publications by Year

This example plots the number of UA publications per year from 1970 onward:

```r
publication_years <- c()
for(article in ua_articles)
{
    if (!is.null(article$publication_year) && !is.na(article$publication_year) && article$publication_year >= 1970)
    {
        publication_years <- c(
            publication_years,
            article$publication_year
        )
    }
}

# Count occurrences of each publication year
year_counts = table(publication_years)

# Plot data
years <- names(year_counts)
counts <- as.vector(year_counts)

data_plot <- data.frame(
    years = as.numeric(names(year_counts)),
    counts = as.vector(year_counts)
)

ggplot(data_plot, aes(x = years, y = counts)) +
    geom_col(fill = "skyblue") +
    labs(
        x = "Publication Year",
        y = "Number of Articles",
        title = "UA Articles per Publication Year"
    )
```
![Bar chart representing the number of UA articles per publication year from 1970 to 2025.](_figures/openalex/UA_Articles_per_Publication_Year_Bar_Chart.png)

### Plot Open Access UA Publications

_Inspired by:_ <a href="https://github.com/ourresearch/openalex-api-tutorials/blob/main/notebooks/institutions/oa-percentage.ipynb" target="_blank">https://github.com/ourresearch/openalex-api-tutorials/blob/main/notebooks/institutions/oa-percentage.ipynb</a>

This example plots the prevalence open access in UA articles from 2000 onward:

```r
# Extract publication years and 'is_open' values
year_oa <- lapply(
  ua_articles,
  function(cur_article)
  {
    data.frame(
      year <- if (length(cur_article$publication_year) == 1)
                cur_article$publication_year
              else
                NA_integer_,
      
      is_oa <- if (length(cur_article$open_access$is_oa) > 0)
                  cur_article$open_access$is_oa
               else
                  NA,
      
      data.frame(
        year = year,
        is_oa = is_oa
      )
    )
  }
)

year_oa <- do.call(rbind, year_oa)

filtered_data <- year_oa |>
  filter(
    !is.na(year),
    year >= 2008,
    year <= 2025
  )

# Count occurrences of (year, is_oa)
count_data <- filtered_data |> count(year, is_oa)

# Reshape to one row per year
data_plot <- merge(
  data.frame(year = sort(unique(filtered_data$year))),
  subset(count_data, is_oa == TRUE, select = c(year, n)),
  by = "year",
  all.x = TRUE
)

names(data_plot)[2] <- "open_access"

data_plot <- merge(
  data_plot,
  subset(count_data, is_oa == FALSE, select = c(year, n)),
  by = "year",
  all.x = TRUE
)

names(data_plot)[3] <- "not_open_access"

data_plot[is.na(data_plot)] <- 0

# OA percentages
data_plot$percent_oa <- round(
  100 * data_plot$open_access / (data_plot$open_access + data_plot$not_open_access)
)

# Stacked bar chart
ggplot(data_plot, aes(x = factor(year))) +
  geom_col(aes(y = open_access + not_open_access), fill = "darkred") +
  geom_col(aes(y = open_access), fill = "darkgreen") +
  geom_text(aes(y = open_access, label = paste0(percent_oa, "%")),
          color = "white",
          vjust = 1.5,
          size = 3
  ) +
  labs(x = "Publication Year", y = "Number of Articles", title = "Open Access UA Articles per Publication Year") + theme_minimal()

```
![Bar chart showing the annual percentage of UA articles published as open access and non-open access from 2008 to 2025.](_figures/openalex/Open_Access_UA_Articles_per_Publication_Year_Bar_Chart.png)

## 4. Searching for Authors

You can search for authors in OpenAlex using external IDs or OpenAlex IDs. The external IDs that are supported at the time of writing are ORCID, Scopus, Twitter, and Wikipedia.

### Using ORCID IDs

You can find the ORCID ID of an author by searching the <a href="https://orcid.org/" target="_blank">ORCID website</a>. In this example, we’ll use the ORCID ID for Dr. Vincent F. Scalfani: <a href="https://orcid.org/0000-0002-7363-531X" target="_blank">https://orcid.org/0000-0002-7363-531X</a>.

```r
endpoint <- "authors"
orcid_id <- "https://orcid.org/0000-0002-7363-531X"

url = paste0("https://api.openalex.org/", endpoint, "/", URLencode(orcid_id, reserved = TRUE))

author_results <- request(url) |>
                    req_url_query(
                        api_key = API_KEY
                ) |>
                req_perform()

author_results_json <- resp_body_json(author_results)

str(author_results_json, max.level = 1)
```

```
List of 21
 $ id                       : chr "https://openalex.org/A5015603191"
 $ orcid                    : chr "https://orcid.org/0000-0002-7363-531X"
 $ observed_orcids          :List of 1
 $ display_name             : chr "Vincent F. Scalfani"
 $ raw_author_names         :List of 4
 $ full_name                : chr "Scalfani, Vincent F."
 $ works_count              : int 185
 $ cited_by_count           : int 730
 $ summary_stats            :List of 3
 $ ids                      :List of 3
 $ affiliations             :List of 6
 $ last_known_institutions  :List of 1
 $ topics                   :List of 5
 $ topic_share              :List of 5
 $ x_concepts               :List of 5
 $ counts_by_year           :List of 18
 $ display_name_alternatives:List of 4
 $ block_key                : chr "v scalfani"
 $ works_api_url            : chr "https://api.openalex.org/works?filter=author.id:A5015603191"
 $ updated_date             : chr "2026-09-22T12:21:30"
 $ created_date             : chr "2016-10-21T00:00:00"
```

### Using OpenAlex IDs

We can also use search queries to find the OpenAlex ID of an author. In this example, we’ll use ‘Michael T. Moen’ as our query.

```r
endpoint <- "authors"
query <- "Michael T. Moen"

url = paste0("https://api.openalex.org/", endpoint)

author_results <- request(url) |>
                    req_url_query(
                      search = query,
                        api_key = API_KEY
                ) |>
                req_perform()

author_results_json <- resp_body_json(author_results)
# Display resulting metadata
author_results_json$meta
```

```
$count
[1] 2

$db_response_time_ms
[1] 43

$page
[1] 1

$per_page
[1] 25

$groups_count
NULL

$x_query
$x_query$oql
[1] "authors where text has (Michael T. Moen)"

$x_query$oqo
$x_query$oqo$get_rows
[1] "authors"

$x_query$oqo$filter_rows
$x_query$oqo$filter_rows[[1]]
$x_query$oqo$filter_rows[[1]]$column_id
[1] "text.search"

$x_query$oqo$filter_rows[[1]]$value
[1] "Michael T. Moen"

$x_query$oqo$filter_rows[[1]]$operator
[1] "has"




$x_query$url
[1] "/authors?filter=text.search:Michael T. Moen"


$cost_usd
[1] 0.001

```



We can then obtain the OpenAlex ID in the results:

```r
openalex_id <- author_results_json$results[[1]]$id
openalex_id
```

```
[1] "https://openalex.org/A5001425006"
```

Now, we can use this OpenAlex ID to obtain the data associated with the author:

```r
endpoint <- "authors"

url = paste0("https://api.openalex.org/", endpoint, "/", URLencode(openalex_id, reserved = TRUE))

author_results <- request(url) |>
                    req_url_query(
                        api_key = API_KEY
                ) |>
                req_perform()

author_results_json <- resp_body_json(author_results)

str(author_results_json, max.level = 1)
```
```text
List of 21
 $ id                       : chr "https://openalex.org/A5001425006"
 $ orcid                    : chr "https://orcid.org/0000-0001-5376-8660"
 $ observed_orcids          :List of 1
 $ display_name             : chr "Reinhold Haux"
 $ raw_author_names         :List of 11
 $ full_name                : chr "Haux, Reinhold"
 $ works_count              : int 393
 $ cited_by_count           : int 6111
 $ summary_stats            :List of 3
 $ ids                      :List of 3
 $ affiliations             :List of 47
 $ last_known_institutions  :List of 1
 $ topics                   :List of 5
 $ topic_share              :List of 5
 $ x_concepts               :List of 5
 $ counts_by_year           :List of 45
 $ display_name_alternatives:List of 11
 $ block_key                : chr "r haux"
 $ works_api_url            : chr "https://api.openalex.org/works?filter=author.id:A5001425006"
 $ updated_date             : chr "2026-09-21T12:20:07"
 $ created_date             : chr "2016-06-24T00:00:00"
 ```
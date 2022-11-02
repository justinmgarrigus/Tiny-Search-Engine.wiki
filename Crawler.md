# Overview 
The goal of the web crawler (`crawl.py`) is to accumulate a collection of hyperlinks given a starting point. These hyperlinks will be given to the Indexer for populating the search engine with searchable content. The crawler will be given a starting hyperlink with embedded links inside, and will iterate through each hyperlink breadth-first until a limit is reached. 

# Execution 
To execute, the following command should be run: 
> `python3 crawl.py <start> <limit> [-o <output>] [-t <timeout>] [--verbose] [--validate]`
> * `<start>`: Hyperlink (string), the starting point of the search. This will be the included as the first item in the output collection. 
> * `<limit>`: Positive integer, describes how many websites to include in the final collection.
> * `<output>`: Where to write the collection of hyperlinks. If this is not included, the collection is printed to stdout. The collection of hyperlinks is represented as a line-separated list of strings. 
> * `<timeout>`: How long to wait for a web response for any website before moving on. By default, this is set to 5 seconds.
> * `verbose`: If supplied, the program will print debug information to stdout. 
> * `validate`: If supplied, websites are pinged to verify discovered hyperlinks actually exist. Websites which do not return a response within the timeout period are not added to the list. 


# Documentation 
Implementation-specific details are included below: 

## CircularQueue
Data is stored in a CircularQueue data structure, where `queue` is an array of strings (hyperlinks) of length `<limit>`; `start_index` stores the first hyperlink which has not yet been processed; and `end_index` stores the first empty spot in the queue:
```
    queue = [a, b, c, d, e, f, g, _, _, _, _, _, _, _, _] 
                ^                 ^
           start_index        end_index
```
In the above example, the user wanted to retrieve 15 total hyperlinks (where `<limit>` = `len(queue)` = 15). The value "a" (denoting the `<start>` hyperlink) was scraped for text and contained 6 embedded hyperlinks, which were added as they were found. The next website that will be searched is the one located at `start_index`, which is denoted by hyperlink "b". The program will end when either `<end_index>` reaches the end of the queue (when the number of hyperlinks found equals the `<limit>`), or `<start_index>` equals `<end_index>` (when no more hyperlinks can be found). When these events occur, the contents of queue will be written to the output. 

## Website Processing
The `process_website` function reads the content on a website and adds hyperlinks to the end of the queue. Then, the main function will repeatedly invoke `process_website` with the first unprocessed element in the queue until either the queue `is_full`, where `start_index == len(queue)`, or the queue `is_limit`, where `start_index >= end_index`. 

Hyperlinks scraped need to match a certain format: for the indexing steps, hyperlinks must be fully qualified and must load HTML pages when opened. When using urllib and BeautifulSoup to extract the text and search for the `a` (hyperlink) fields, correct results like "http://www.acm.org/" and "https://api.semanticscholar.org/CorpusID:3023076" are retrieved, but incorrect links like "#cite_note-14", "None", and "/wiki/Natural_language_processing" are returned as well. To correct these, several precautions are performed: 
* Hyperlinks must be 'partially valid' by being non-null, having a length greater than 0, not beginning with a '#', and not containing a '<'.
* If hyperlinks do not contain a '//', then the input website's `domain` is prepended (in this case, the `domain` of "https://en.wikipedia.org/wiki/Computer_science" is "https://en.wikipedia.org". 
* If the `--validate` flag is given, then corrected hyperlinks which match these rules are pinged and are added only if they return a response.

# Testing 
To test the file, run `python3 -m unittest crawl.py -v -b` and ensure that each test passes. Certain tests may fail due to websites being down or taking too long to respond; this does not indicate an error in the program, and means the test should be run after a minute of waiting. If the test still fails, then attempt to run the test manually and observe the program output. The tests are detailed as follows: 
* test_cla_00_no_args: `python3 crawl.py`
* test_cla_01_limit_not_numeric: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science limit` 
* test_cla_02_limit_negative: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science -10` 
* test_cla_03_output_directory_unknown: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -o /some/nonexistant/directory/file.out`
* test_cla_04_timeout_not_numeric: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -t timeout`
* test_cla_05_timeout_negative: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -t -3.14`
* test_cla_06_unknown_option: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -q`
* test_cla_07_verbose_misspelled: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 --verboseoutput`
* test_cla_08_validate_misspelled: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 --validation`
* test_cla_09_multiple_output_specified: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -o file1.out -o file2.out`
* test_cla_10_multiple_timeout_specified: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 10 -t 5 -t 10` 
* test_not_enough_links: `python3 crawl.py https://crouton.net/ 10 --verbose`
* test_repeat: `python3 crawl.py https://en.wikipedia.org/wiki/Computer_science 250`
* test_timeout: `python3 crawl.py https://crouton.net 10 -t 0.0001 --verbose`
* test_validate: `python3 crawl.py https://www.cs.rice.edu/CS/compilers/ 3 -t 10 --verbose --validate`
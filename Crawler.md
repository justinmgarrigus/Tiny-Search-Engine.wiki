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
In the above example, the user wanted to retrieve 15 total hyperlinks (where `<limit>` = `len(queue)` = 15). The value "a" (denoting the `<start>` hyperlink) was scraped for text and contained 6 embedded hyperlinks, which were added as they were found. The next website that will be searched is the one located at `start_index`, which is denoted by hyperlink "b". The program will end when either `<end_index>` reaches the end of the queue (when the number of hyperlinks found equals the `<limit>`), or `<start_index>` equals `<end_index>` (when no more hyperlinks can be found): at this point, the contents of queue will be written to the output. 
# Search Indexing Pipeline Processing
Welcome to search indexer - this is a project created to help people index documents into a search engine quickly.  

Please note: this project is **in development**.  So if you're going to download it, please try the master branch, which would be the most stable.

Although still in development, below is a description of what this project aims to accomplish, the general architecture chosen for this project, and a list of milestones so it can turn into a more usable project.

# Goals of this project
## Goal one: to have a place to test new search features on a large and accurate corpus of data
This project will usually use wikipedia data as a sample entry.  I've been working in search for over a decade and find that there's no project out there that makes it easy to index a ton of data quickly to test new features of a search engine.  
## Goal two: quickly test a data set against a different search engine
The architecture I'm creating will allow for a simple client event processor to take in a search document and write code to map said document into a search client.  Although I intend to support solr and opensearch for now, adding new search engines is a matter of creating a scaffolding service that would grab the final document to map into the right environment.
## Goal three: Allow for scaling of index pipelines between multiple machines using multiple languages
Let's be real - Java isn't cutting it for the dataheads out there (who can blame them?).  We need the ability to create a data processing step in multiple languages.  This project will support the ability to interject a new service into the pipeline an process documents in the message stream.
## Goal four: Allow for configurable performance scaling between each step of a pipeline
So each step of indexing tends to have a single huge bottleneck somewhere in between.  These bottlenecks often involve calculating through large sets of data, calling outside services that are throttled, enhancing the document that's ready to index, and more.  The main point - search documents tend to be pretty independent of one another.  So offloading resource-intensive tasks to multiple machines sounds like a great idea.  Thanks to technologies like Kafka or RabbitMQ, this task becomes as easy as configuring workers and the host producer/consumers of this data.
## Goal five: Stay up-to-date and relevant (pun intended)
I'm doing my best with keeping the libraries to be the latest version. 
## Goal six: Index a ton of sets of popular and useful data
Once I conquer the wikipedia data set, here's just a few data sets I'd like to support:
* lat/long IP address data
* Weather
* City transportation data
* City 311 data
* Twitter/any social media
.. anything we can think of that's free and open 

# General Architecture
This project heavily uses spring boot via open cloud streams on kafka with avro object serialization.  To be more specific:
* Spring boot - initial software broker
* Spring boot cloud streams - allows for implementing a generic messaging service via spring, allowing for a user to more easily swap out messaging tehnology
* Kafka - messaging software that's popular for processing data.
* Avro - serialization/deserialization and service platform that would work in multiple languages.
* solr - search engine to use for the final searching

Below is a general data flow of where this project is aiming to complete:
![search_indexer drawio (1)](https://user-images.githubusercontent.com/313612/196556609-beb160c6-3832-43a2-8845-6eacb2991690.png)


h1. Abstract
So right now we're at the near one-year mark of working on this project.  Time to go over what features we want and how we'll evolve for 2024.

Features slated for 2024:
* Basic front end for configuration and deployment
* Better container support
  * Full kubernetes deployment via helm
  * All projects registered in DockerHub
* More GRPC services
  * Tokenization
  * Whitespace
  * RawDocument to PipeDocument transformer
* More first class services for Kafka pipeline
  * Web Crawler
  * 311 city data
  * IRS income data
* Search engine integration
  * Solr 9.x
  * OpenSearch


In addition to new features, we hope to expand the team, which is just me right now, to more folks so we can move the above features faster.

# 2024 Features Roadmap

## Feature priority
1. Better container support
2. Search engine integration (solr 9.x)
3. More first class services
4. More gRPC pipeline services
5. Basic front end

## Feature details

### Basic Front End
Right now there's currently 8 microservices that allow for a full crawl of Wikipedia through a Kafka protocol buffer serialization.  However, once these initial services are containerized, there's going to be an ongoing effort to make a real administrative interface.  

The general idea is that we want to minimize time to spin up all the microservices and allow for reprocessing of data from any point of the kafka pipeline.

Also, we would like to "instantly" make any gRPC services available through consul.  This means configurable dynamic pipelines for data processing of PipeDocument types.

### Better Container Support
This application was built on Micronaut, which is made for first class container support.  However, I've been coding this by testing via deployable JARs.  Therefore, I'm going to make some of the containers on a GraalVM where possible (note that some utilities such as OpenNLP and PyTorch are very difficult to configure with GraalVM).  

The idea is simple: after everything is containerized, the suite of software is going to run and we'll make helm charts to deploy them in a kubernetes cluster.  Problem right now is that we don't have money to spend on an AWS or Azure, etc account to test this - so I'm going to test on a suite of Raspberry Pi computers and my Ubuntu server which sports a 2070 for pytorch processing.

I really have no idea how to accomplish this, which is why I chose micronaut to begin with.  I figured if I can see someone do this in 10 minutes via a snazzy demo - can't be that hard to pull off right?

### More gRPC services
The kafka pipeline transforms data until we get a consistent RawDocument or PipeDocument format.

The idea is this:
1. Document type converts to a PipeDocument for initial processing
2. PipeDocument passes to the Pipe service for processing through a set of gRPC services
3. The resulting PipeDocument becomes an EnhancedDocument
4. The EnhancedDocument is meant to be the "final" record and can be used to pass to any consumers that wish to use it

This section, "More gRPC services" is focusing on step 2 above.


### More first class services for Kafka pipeline

Right now, before a document becomes a PipeDocument, it's a WikiArticle.  There's a transformation that occurs within this.  Essentially, it's just a wiki markup parser.

The next big step is to wrap the [Tika Server Project](https://cwiki.apache.org/confluence/display/TIKA/TikaServer) into a gRPC service.  This gRPC service will take in a "RawDocument" record (basically a wrapper around tika server) and output a PipeDocument for the Pipe Processor service.  Then, this gRPC service is going to be wrapped around a Kafka record.

The basic idea flow can be visualized as follows:
(insert diagram from draw.io here)

This is going to allow us to crawl any website and put it into a kafka pipeline for document processing.

### Search Engine Integration


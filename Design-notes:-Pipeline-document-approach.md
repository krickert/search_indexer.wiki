The main goal of this project isn't really to parse the wiki pages, it's to define a solid indexing pipeline that's totally scalable.

To achieve this goal, we want the ability to have pipeline steps in other languages.

So we're going to define a pipeline API that has the following features:

* Each step of the pipeline, we're going to pass the same document structure between steps
* within each step, allow for the fields to be manipulated. 
* allow for custom fields in the model that will be explicitly set.  it's important not to allow system fields to be mixed with non-system fields.
* allow for the processing service to choose an offset to redo the topic processing from a date or processing ID
* custom pipeline steps can either be native in java on the same JVM or run over avro to allow for steps to be remote.  This can be done by having a SearchIndexerAvro step that has the config parameters for the service

The indexing pipeline interface is going to simply input a document in and take the document out.  Anything in between is up to the developer.  However, any additional fields have to be in the custom field portion of the object - otherwise it's GIGO for the data flow.

The Avro indexing pipeline step is going to take the following configuration properties:
* Server connection props (figuring this out, no SSL at first - maybe avro handles this and something is already available?)
* each indexing step is going to have a generic service - the underlying code will take in an avro protocol as an input.  This needs to have a schema in memory so it knows what it is.  At first we don't have to be fully dynamic, it just has to be a class name and it'll be expected that it's in the model project.  Future versions will utililze some sorta snazzy schema registry.
* there is going to be an option to make an indexing step in java fully native without any expectations.  Just a simple interface.
* will do the steps serially and then introduce a parallel step as well.  
* will allow a pipeline to be a pipe as well.  This can allow for a lot of extendability but a lot of validation code (no cycles mainly)
* pipeline orders will be filled out through an application yaml file.  
* for a front-end - we need to find some sorta snazzy yaml tool

After the pipeline step is completed, then 


This page explains how I could run a test using rdfstore.js. 
On Mac terminal type:

    'mongod'

then go to terminal>shell>New Window>Basic
and type:

    'mongo'

then go to terminal>shell>New Window>Basic
and type:

    'node'

then go to terminal>shell>New Window>Basic
and type 'node' followed by the address where you save this code on your computer, in my case:

   'node /Users/mehrdadniknam/NodeProjects/TestRdfstore/Test10.js'

Bellow is my code inside Test10.js: 

    var rdfstore = require('rdfstore');
    fs = require('fs');
    new rdfstore.Store({persistent:true, 
                    engine:'mongodb', 
                    name:'myappstore', // quads in MongoDB will be stored in a DB named myappstore
                    overwrite:true,    // delete all the data already present in the MongoDB server
                    mongoDomain:'localhost', // location of the MongoDB instance, localhost by default
                    mongoPort:27017 // port where the MongoDB server is running, 27017 by default
                   }, function(store){
     <http://example.org/people>', function() {
      var rdf1 = fs.readFileSync('/Users/mehrdadniknam/NodeProjects/TestRdfstore/Student.owl').toString();

    store.load("text/turtle", rdf1, function(s, d) {
  
    
     store.execute("SELECT * WHERE { ?s ?p ?o } LIMIT 10", function(success, results){
      console.log(success, results);
         });
          });
     });


In the above code, Student.OWL is an RDF file that I created in protege and includes a student information in RDF Format. I have saved this file on my hard drive. Executing this code shows the student information in RDF in Mac Terminal. If you want to run this code, you need to create this Student.OWL file and save it on your hard drive.

if you find  this page helpful, please cite my articles at: 

http://ascelibrary.org/action/doSearch?ContribStored=Niknam%2C+M

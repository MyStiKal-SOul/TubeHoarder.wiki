Acquisition Workflow


Upon launching the application, the user provides the following information before acquiring the target videos:

* Case identifier
* Thread count
* Destination directory
* Target YouTube URLs 

The application then:

* Creates structured case directories
* Queries two public IP verification endpoints
* Records start timestamp (UTC)
* Begins concurrent acquisition threads depending on the Thread count option selected

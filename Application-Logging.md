__Challenge__: Developers should quickly be able to use logs to debug during development.  Production logs should allow for quick access to any issues that may arise.

Implement consistent logging for all of our server side apps.

__Spec__: 

Logging levels:

* Dev: to be outputted in development environment only
* User (prod): to be outputted in dev and production environments 

All logs should contain:

* context uuid to identify a particular execution (aka, run of Sponge or a Request/Response execution from a web server.)
* the name of the function that is executing
* a readable message including relevant data 

Logs should write to stdout so they can be directed flexibly.
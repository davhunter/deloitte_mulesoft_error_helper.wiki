This project is a PoC version of a MuleSoft Anypoint Error Handler. It includes a **mapping exception strategy** that can be referenced by APIs in other Mule projects, so that errors are handled in a consistent and standardized way.

Errors are returned in JSON format, with the following structure:

    {
        "errorCode": 123,
        "message": "Bad Input",
        "description": "missing information" 
    }

The intent, and the reason this library exists, is that every exception encountered at an organization will be not only handled consistently, but also have unique error #'s associated with them, so that clients of our APIs can built appropriate exception handling code.

# API docs
JavaDoc documentation can be found [here](https://davhunter.github.io/deloitte_mulesoft_error_helper/apidocs/)

# Builds
As currently written, the POM is expecting a **remote repo**, to which this project is deployed. The remote repo is on a machine named `BuildBox`, where **Apache Archiva** is listening on port `8082`. It is set up internally in the author's environment using Jenkins to do the building and deploying to this internal, remote repo.

The POM would need to be modified to work with an alternate remote repo to build correctly.
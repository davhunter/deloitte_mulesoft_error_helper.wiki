This project is a PoC version of a MuleSoft Anypoint Error Handler. It includes a **mapping exception strategy** that can be referenced by APIs in other Mule projects, so that errors are handled in a consistent and standardized way.

Errors are returned in JSON format, with the following structure:

    {
        "errorCode": 123,
        "message": "Bad Input",
        "description": "missing information" 
    }

The intent, and the reason this library exists, is that every exception encountered at an organization will be not only handled consistently, but also have unique error #'s associated with them, so that clients of our APIs can built appropriate exception handling code.

Typically, this project would be built internally by an organization, deployed to a remote repository, and included as a Maven dependency by other Anypoint API projects within the organization. As new types of exceptions are needed, they would be created in this project, and whatever CI tool is running should re-deploy to the remote repository. The intent is that any projects including this one as a maven dependency would be depending on version `1.0.0-SNAPSHOT` (not version 1.0, or another specific version); the intent is to have Maven continually downloading the latest JAR for this project whenever dependent projects are built, so they always have the latest exceptions included.
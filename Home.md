# In-depth discussions

Here is presented thoughts and reasoning behind the decision making of this application.

## Der Die Das, the idea behind it

This application was built had the intention of provide a useful application, along with a nice sample of Spring Boot applications and design choices. Tests are also an important component here.

## Why Spring Boot?

Spring is the most used framework in Java web development, and Spring boot gives, out of the box features which we do not have to configure, making the perfect choice to start a project. Whenever you wish to customize something, you do so incrementally.

## Tests

Tests are a big part of any software, and also here they play a bigger role. For this application there are 3 types of tests:
- Unit tests - classic unit tests that should test every single part of the code. Unfortunately not all of it is being tested, but enough sample is provided.
- Integration tests for repositories - It is quite useful to test methods added apart from the standards one being tested, even if they are obvious. These tests make sure they do what are they are supposed to, in the context of the application, and that the entities are correctly mapped.
- Integration tests for the APIs - here calls area made to the REST API endpoints, testing their response. The idea is not to test every single business logic (done by unit tests), but to make sure the APIs behave nicely and together. Moreover, it is used Spring REST API docs to document the application using these Integration tests.

## Documentation

This is one of the trickiest part in software development. Indeed, writing a through documentation of every single piece of code, has two problems:
- no one will read it;
- no one will maintain it;

So for this, the following approach was taken:
- javadocs were written for every entity and the most important services. These will help developers understand better what the code does, and also give insights for some technical decisions.
- Spring REST API docs - Instead of creating a separate document for APIs, or simply adding javadocs, a better strategy is to document the integration tests themselves. Using Spring Rest Docs, the API itself is documented inside the integration tests. This makes the documentation alive, easy to maintain and understand.

## Authentication

Many options are provided, and here API authentication with JWT token was chosen due to the following reasons:
- JWT is quite light weighted;
- it can be done in such a way where sessions are needles;

## Docker

There is the possibility of running this application using Docker. This is quite useful when one does not wish to setup the whole development environment, as well as holding all the benefits of deploying the application in a containerized environment.

## Profile for nosecure application

Note that one interesting profile available, is the so called `nosecure` one. When used, the application is run with Spring Security disabled. This is quite advantageous for development and testing where one does not want to care about authentication.

## Vulnerabilities

Nothing is perfect and this software has a few issues, such as:
- ids are used as references to access services, which could be a problem. If they are incrementally created, others could know, for instance, how many users are in the system. Such information is not nice to be disclosed. Moreover, this gives away potential user ids. An alternative is to always provide random hashes instead of numbers, so any guesses would be virtually impossible.
- There is method for fetching users by id, which basically can access information of any user. This obviously is not desired. This method should only be accessible to users with higher roles, and not by everyone.


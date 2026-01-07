## About this project 

This project is meant to be basically a sandbox for exploring different parts of the development and deployment of APIs. The idea is to create an API in C# capable of serving an theoretical e-commerce website ( which I'll p
A lot of the decisions made here will be based on my current professional context, so not everything wil use the most up to date technologies or follow the most optimal way to do things.
I will, however, try to establish some rules for myself. Here they are:

- I should follow something similar to the [Trunk Based Development](https://trunkbaseddevelopment.com/)
- I need to try as best as I can to follow the [12 factors](https://12factor.net/) during the development of this API
- I need to create a pipeline to run the tests and build new images when the PRs are approved
- It needs to be easy to just deploy a bunch of api instances to horizontally scale
- All features should be tested
- It needs to be easy to run the tests
- It needs to be easy for anyone to setup and run this project ( at least for testing and experimenting )
- I cant be dumb and do early optimizations. Just optimize when there is a clear argument for it

## Roadmap

This will be an initial roadmap to guide the development of this project. Please note that, as things progress, this roadmap should evolve and change

- [ ] Setup Swagger
- [ ] Create a base dockerfile for the project
- [ ] Figure out how do I connect this to a db
- [ ] Setup a db container (probably)
- [ ] Orchestrate the db and api containers ( probably with docker-compose? )
- [ ] Find some way to populate the DB with some testing data everytime a new container is created
- [ ] Think of initial routes 
- _maybe here is the time to create an initial iteration of a simple front end that consumes this, we'll see when we get there_

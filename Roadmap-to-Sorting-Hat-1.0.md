# Roadmap 1.0

Sorting Hat was been used as a command line tool but also as a library. Despite this usage, Sorting Hat was not conceived for the simultaneous access of multiple actors to its data. This causes many problems and and produces complex workflows to operate it.

To solve this problems, Sorting Hat will be converted into a web service. This implies many changes in the project. This is a summary of these changes:

* Implement the web service (using Django framework)
* Improve the data model (currently implemented using SQLAlchemy)
* Define an API to access data and execute operations (using GraphQL)
* Implement a basic client library to avoid the usage of wire protocols
* Create a UI web interface based on Hatstall tool

## Tasks

- [x] Replace SQLAlchemy ORM by Django ORM (https://github.com/chaoss/grimoirelab-sortinghat/issues/166)
- [x] Implement basic search API using GraphQL (https://github.com/chaoss/grimoirelab-sortinghat/issues/167)
- [x] Implement GraphQL mutations to add/remove organizations and domains (https://github.com/chaoss/grimoirelab-sortinghat/issues/173)
- [ ] Redefine Organizations command line client (https://github.com/chaoss/grimoirelab-sortinghat/issues/174
- [ ] Implement GraphQL mutations to add/remove identities (https://github.com/chaoss/grimoirelab-sortinghat/issues/178 and https://github.com/chaoss/grimoirelab-sortinghat/issues/179)
- [ ] Implement GraphQL mutation to edit a profile identity (https://github.com/chaoss/grimoirelab-sortinghat/issues/184)
- [ ] Implement GraphQL mutations to enrol/withdraw identities (https://github.com/chaoss/grimoirelab-sortinghat/issues/185 and https://github.com/chaoss/grimoirelab-sortinghat/issues/186)
- [ ] Implement GraphQL mutation to move identities (https://github.com/chaoss/grimoirelab-sortinghat/issues/187)
- [ ] Implement GraphQL mutation to merge identities (https://github.com/chaoss/grimoirelab-sortinghat/issues/188)

## Unscheduled tasks

- CRUD operations for organizations and domains
- CRUD operations for identities (add, remove)
- Log command
- Show command
- Basic client API methods (add, remove)
- SortingHat command line client supporting basic operations (add, rm, orgs, show)
- First UI
- Remaining commands
- Sync command
- UI improvements
- Release
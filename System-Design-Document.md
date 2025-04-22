## Tools Used
* Docker
* Python 3.13
* FastAPI
* SQLModel (first time to use in this project)
* PostgreSQL

## Docker Setup
* Created two containers: one for the API and one for the PostgreSQL database.

## Learnings
* FastAPI host should use 0.0.0.0 in docker container so it can be accessed outside the container
* Existence of Python UV tool. Will use this on the next project.
* Cleanup PostgreSQL tables in container when table changes are made


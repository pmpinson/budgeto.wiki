project to test some new technos and made some reflexion on architecture.

the project is divided in 2 parts :

[budgeto-service](budgeto-service) : java rest api to deserve features around persistence storage

[budgeto-web](budgeto-web) : web ui to simplify data view and data update

# environnement config

run mongo container for test
`sudo docker run -d -p 9100:27017 --name mongo-srv-budgeto-test mongo`

you can connect to it with
`sudo docker run -it --rm --name mongo-budgeto-test --link mongo-srv-budgeto-test:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'`

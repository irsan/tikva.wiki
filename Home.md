Welcome to Tikva

# First Installation

## Init Vault

* In the docker-compose.yml you have the correct mount for service vault
* Run vault init

    docker-compose exec vault vault init

* Authenticate the Vault using the "Root Token"

    docker-compose exec vault vault auth

* Vault mount according to the MODE of the server, for example, MODE=tikva

    docker-compose exec vault vault mount -path=tikva generic

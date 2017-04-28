Welcome to Tikva

# First Installation

## Init Vault

1  In the docker-compose.yml you have the correct mount for service vault
2  Run vault init

    docker-compose exec vault vault init

3  Vault mount according to the MODE of the server, for example, MODE=tikva

    docker-compose exec vault vault mount -path=tikva generic

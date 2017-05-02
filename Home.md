Welcome to Tikva

# First Installation

## Init Vault

1, In the docker-compose.yml you have the correct mount for service vault

2, Run vault init

    docker-compose exec vault vault init

3, Authenticate the Vault using the "Root Token"

    docker-compose exec vault vault auth

4, Vault mount according to the MODE of the server, for example, MODE=tikva

    docker-compose exec vault vault mount -path=tikva generic

5, Write <MODE>/properties into vault, for example, MODE=tikva

    docker-compose exec vault vault write tikva/properties expressSessionSecret=<..> slackAccessToken=<..> slackVerificationToken=<..> slackTokenTikva=<..> witaiToken=<..> gitWebhookSecret=<..>
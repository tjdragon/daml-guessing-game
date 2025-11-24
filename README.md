# daml-guessing-game
Number Guessing Game in DAML

##
MAIN

~/.daml/sdk/2.10.2/daml/daml start (or build / clean)

## TEST
SETUP

~/.daml/sdk/2.10.2/daml/daml script --dar .daml/dist/*.dar --ledger-host localhost --ledger-port 6865 --script-name Setup:playGame

**Example Testnet Config**

HTTP_PORT=11404
PUBLIC_HTTP_PORT=true

NODE_IS_VALIDATOR=true

NETWORK_PASSPHRASE="DLI Network ; September 2015"

ALLOW_LOCALHOST_FOR_TESTING=true

KNOWN_PEERS=[
"mxnc-node01.distributedledgerinc.com", 
"mxnc-node02.distributedledegrinc.com", 
"mxcn-node2.distributedledgerinc.com"]

DATABASE="postgresql://dbname=stellar user=postgres password=PwMYPgzgeKjGvrcVZ host=localhost"

NODE_SEED="SA5GE4ZV4LDB6GHLVQNR2DHAZTBETNPGGAKKMIKAHFYGYJGBXYDA5ZHW self"

UNSAFE_QUORUM=true
FAILURE_SAFETY=1

#The public keys of the Stellar testnet servers
[QUORUM_SET]
THRESHOLD_PERCENT=51 # rounded up -> 2 nodes out of 3
VALIDATORS=[
"GDKXE2OZMJIPOSLNA6N6F2BVCI3O777I2OOC4BV7VOYUEHYX7RTRYA7Y  dli1",
"GCUCJTIYXSOXKBSNFGNFWW5MUQ54HKRPGJUTQFJ5RQXZXNOLNXYDHRAP  dli2",
"GC2V2EFSXN6SQTWVYA5EPJPBWWIMSD2XQNKUOHGEKB535AQE2I6IXV2Z  dli3"]


#The history store of the Stellar testnet
[HISTORY.h1]
get="curl -sf http://s3-eu-west-1.amazonaws.com/history.stellar.org/prd/core-testnet/core_testnet_001/{0} -o {1}"
          
[HISTORY.h2]
get="curl -sf http://s3-eu-west-1.amazonaws.com/history.stellar.org/prd/core-testnet/core_testnet_002/{0} -o {1}"
         
[HISTORY.h3]
get="curl -sf http://s3-eu-west-1.amazonaws.com/history.stellar.org/prd/core-testnet/core_testnet_003/{0} -o {1}"
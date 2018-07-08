```
plugin = p2p
plugin = webserver
plugin = follow
plugin = market_history
plugin = tags

plugin = network_broadcast_api
plugin = witness_api

enable-plugin = tags_api
enable-plugin = database_api
enable-plugin = social_network
enable-plugin = account_by_key
enable-plugin = witness
enable-plugin = account_history
enable-plugin = chain
enable-plugin = json_rpc
enable-plugin = p2p
enable-plugin = webserver
enable-plugin = follow
enable-plugin = market_history
enable-plugin = tags
enable-plugin = network_broadcast_api
enable-plugin = witness_api
enable-plugin = condenser_api
enable-plugin = network_broadcast_api

public-api = account_by_key_api account_history_api block_api chain_api condenser_api database_api follow_
api market_history_api network_broadcast_api tags_api witness_api

# Defines a range of accounts to track as a json pair ["from","to"] [from,to]. Can be specified multiple t
imes
# track-account-range =

# the location of the chain shared memory files (absolute path or relative to application data dir)
shared-file-dir = "blockchain"

# Start size of the shared memory file. Default: 2G
shared-file-size = 2G

# Increasing size on reaching limit of free space in shared memory file (see min-free-shared-file-size). D
efault: 2G
inc-shared-file-size = 2G

# Minimum free space in shared memory file (see inc-shared-file-size). Default: 500M
min-free-shared-file-size = 500M

# Check free space in shared memory each N blocks. Default: 1000 (each 3000 seconds).
block-num-check-free-size = 1000

# Pairs of [BLOCK_NUM,BLOCK_ID] that should be enforced as checkpoints.
# checkpoint =

# flush shared memory changes to disk every N blocks
# flush-state-interval =

# maximum microseconds for trying to get read lock
# push blocks and transactions from one thread
single-write-thread = 0

# remove votes before defined block, should speedup initial synchronization
clear-votes-before-block = 0

# virtual operations will not be passed to the plugins, helps to save some memory
skip-virtual-ops = 0

# enable calling of plugins for operations on push_transaction
enable-plugins-on-push-transaction = 1

# Set the maximum size of cached feed for an account
follow-max-feed-size = 500

# Track market history by grouping orders into buckets of equal size measured in seconds specified as a JS
ON array of numbers
market-history-bucket-size = [15,60,300,3600,86400]

# How far back in time to track history for each bucket size, measured in the number of buckets (default:
5760)
market-history-buckets-per-size = 5760

# Defines a list of operations which will be explicitly logged.
# history-whitelist-ops =

# Defines a list of operations which will be explicitly ignored.
# history-blacklist-ops =

# Defines starting block from which recording stats.
# history-start-block =

# The local IP address and port to listen for incoming connections.
# p2p-endpoint =

# Maxmimum number of incoming connections on P2P endpoint.
# p2p-max-connections =

# The IP address and port of a remote peer to sync with. Deprecated in favor of p2p-seed-node.
# seed-node =

# The IP address and port of a remote peer to sync with.
# p2p-seed-node =

# Defines a range of accounts to private messages to/from as a json pair ["from","to"] [from,to)
# pm-account-range =

# StatsD endpoints that will receive the statistics in StatsD string format.
# statsd-endpoints =

# Default port for StatsD nodes.
statsd-default-port = 8125

# Local http endpoint for webserver requests.
# webserver-http-endpoint =

# Local websocket endpoint for webserver requests.
# Local websocket endpoint for webserver requests.
# webserver-ws-endpoint =

# Local http and websocket endpoint for webserver requests. Deprectaed in favor of webserver-http-endpoint
 and webserver-ws-endpoint
rpc-endpoint = 127.0.0.1:9090
rpc-http-endpoint = 127.0.0.1:9091
rpc-http-allowip = 127.0.0.1

# Number of threads used to handle queries. Default: 256.
webserver-thread-pool-size = 256

# Enable block production, even if the chain is stale.
# enable-stale-production =

# Percent of witnesses (0-99) that must be participating in order to produce blocks
# required-participation =

# name of witness controlled by this node (e.g. initwitness )
witness = "cyberfounder"
# witnessone

# name of miner and its private key (e.g. ["account","WIF PRIVATE KEY"] )
miner = ["miner1", "5JVFFWRLwz6JoP9kguuRFfytToGU6cLgBVTL9t6NB3D3BQLbUBS"]

# Number of threads to use for proof of work mining
# mining-threads =

# WIF PRIVATE KEY to be used by one or more witnesses or miners
private-key = 5KFHE79DPfNuziVYmUPFUipmkM2bxq1uc1z8jZsfYZGtosEYFEi
# 5JVFFWRLwz6JoP9kguuRFfytToGU6cLgBVTL9t6NB3D3BQLbUBS

# Account creation fee to be voted on upon successful POW - Minimum fee is 100.000 STEEM (written as 10000
0)
# miner-account-creation-fee =

# Maximum block size (in bytes) to be voted on upon successful POW - Max block size must be between 128 KB
 and 750 MB
# miner-maximum-block-size =

# SBD interest rate to be vote on upon successful POW - Default interest rate is 10% (written as 1000)
# miner-sbd-interest-rate =

# declare an appender named "stderr" that writes messages to the console
[log.console_appender.stderr]
# console appender stream
stream = std_error

# declare an appender named "p2p" that writes messages to p2p.log
[log.file_appender.p2p]
# filename can be absolute or relative to this config file
filename = logs/p2p/p2p.log

# route any messages logged to the default logger to the "stderr" logger we declared above, if they are in
fo level are higher
[logger.default]
# log level of "default" logger (all|debug|info|warn|error|off)
level = warn
# appender(s) of "default" logger
appenders = stderr

# route messages sent to the "p2p" logger to the p2p appender declared above
[logger.p2p]
# log level of "p2p" logger (all|debug|info|warn|error|off)
level = warn
# appender(s) of "p2p" logger
appenders = p2p
```
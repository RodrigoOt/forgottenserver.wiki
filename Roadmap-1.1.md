=====================
* Non-blocking SQL queries
* Idle state for NPCs
	* there is no reason for NPCs to walk or talk if no one is there to see it
* Rewrite admin protocol
	* allow clients to send Lua code for the server to execute
* Add stronger hashing options
	* perhaps PBKDF2/scrypt
	* preferably without external dependencies
* Use max packet length from MySQL in DBInsert class to know when it is appropriate to execute the query
* Custom item attributes
* Recover from CR_SERVER_LOST and CR_SERVER_GONE_ERROR errors in Database (block threads until we're reconnected)
* Lua scripts for quests
* XTEA SIMD

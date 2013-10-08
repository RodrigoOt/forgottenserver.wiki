=====================
* Non-blocking SQL queries
* Idle state for NPCs
	* there is no reason for NPCs to walk or talk if no one is there to see it
* Rewrite admin protocol
	* allow clients to send Lua code for the server to execute
* Rewrite SHA1 implementation
	* current implementation is old and can be improved (the 0xFFFFFFFF masking can be removed if we use uint32_t instead of unsigned int)
* Add stronger hashing options
	* perhaps bcrypt
	* preferably without external dependencies
* Use max packet length from MySQL in DBInsert class to know when it is appropriate to execute the query
* Custom item attributes
=====================
* Replace boost::system_time with std::chrono
* Move old Lua functions to compat.lua
* Move commands to talkactions
* Extended opcodes ([#190](https://github.com/otland/forgottenserver/issues/190))
* Documentation
* Recover from CR_SERVER_LOST and CR_SERVER_GONE_ERROR errors in Database (block threads until we're reconnected)
* ~~Inbox pagination ([#176](https://github.com/otland/forgottenserver/issues/176))~~
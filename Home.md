
# TODO


- [x] nwnx4_gui: port to either the latest Qt library, or at least an up-to-date wxwidgets library
- [ ] xp_ruby: I could not find any up-to-date prebuilt Ruby C library to link against
- [ ] xp_chat does not work (error triggered when a player enters the server). This plugin is probably useless since you can set a custom OnChat script in the module properties.
- [ ] xp_mysql
  + [ ] Handle server disconnections more gracefully (reconnect and relaunch the query?)
  + [ ] Provide a way to execute a query when a connection is established (like for executing `SET NAMES utf8`)
  + [ ] Provide a way to prepare statements and send arguments without escaping them (similar to what is done with SCO statements)
  + [ ] Add timers to measure query time (with a config switch)
- [ ] xp_sqlite
  + [ ] It shouldn't be very hard to implement SCORCO
- [ ] Setup Github Actions (or similar) to automate tests and release binaries
- [ ] Wine compatibility: Investigate why nwnx4 cannot hook to nwn2server on Linux + Wine, and find some solutions. Being able to use nwnx4 on Wine would allow us to create nwn2server Docker containers.


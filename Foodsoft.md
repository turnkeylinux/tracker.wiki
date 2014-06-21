[Foodsoft](/foodcoops/foodsoft) is web-based software for non-profit foodcoops. It would be useful to have a virtual appliance so that users can easily test it and perhaps use for deployment.

Repository is at https://github.com/foodcoops/turnkeylinux-foodsoft

To be done for first release:
- [x] Redis
- [x] Start resque worker (and restart when changing versions)
- [x] Silence rails console output
- [x] Make sure sending emails works (insofar Postfix [can](http://www.turnkeylinux.org/forum/support/20120413/smtp-turnkey-lamp) deliver)
- [x] Submit to TurnKey Linux - [#216](https://github.com/turnkeylinux/tracker/issues/216)

# Ideas
* Allow to seed database for demoing
* Allow to reset database from console
* Allow to edit configuration and reload app (or wait for upstream to put config in database)
* Allow to select plugins (&fork) and reload app
* Auto-generate crontab using whenever on appliance build
* Update software from console?
* Install resque-web

# Implemented ideas
* Allow to select fork to run (foodcoops / foodcoop-adam)

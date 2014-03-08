[Foodsoft](/foodcoops/foodsoft) is web-based software for non-profit foodcoops. It would be useful to have a virtual appliance for testing and, perhaps, deployment.

Repository is at https://github.com/foodcoops/turnkeylinux-foodsoft

To be done for first release:
- [ ] Redis
- [ ] Start resque worker (and restart when changing versions)
- [ ] Make sure sending emails works
- [ ] Silence rails console output

# Ideas
* Allow to seed database for demoing
* Allow to reset database from console
* Allow to edit configuration and reload app (or wait for upstream to put config in database)
* Allow to select plugins (&fork) and reload app
* Update software from console?
* Install resque-web

# Implemented ideas
* Allow to select fork to run (foodcoops / foodcoop-adam)

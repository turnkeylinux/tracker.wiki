Virtual Machine, Runtime, and JIT for PHP (a Facebook open source project)

### What is HHVM?

HipHop VM (HHVM) is a new open-source virtual machine designed for executing programs written in PHP. HHVM uses a just-in-time compilation approach to achieve superior performance while maintaining the flexibility that PHP developers are accustomed to. HipHop VM (and before it HPHPc) has realized > 5x increase in throughput for Facebook compared with Zend PHP 5.2.

HipHop is most commonly run as a standalone server, replacing both Apache and modphp.

### HHVM in Turnkey Linux

We can have HHVM in Turnkey Linux, either:

- Standalone appliance: basically some kind of Turnkey LAMP, but HHVM replacing both Apache and modphp  (and the Zend Engine)
- Standalone appliance: basically some kind of Turnkey LAMP, but HHVM replacing modphp (and the Zend Engine), but keeping Apache
- Standalone appliance: basically some kind of Nginx PHP FastCGI Server, but HHVM replacing modphp (and the Zend Engine), but keeping Nginx
- HHVM included in Turnkey LAMP, not a standalone appliance, with a some kind of Webmin switch, to switch between HHVM or the Zend Engine.
- HHVM included in Nginx PHP FastCGI Server, not a standalone appliance, with a some kind of Webmin switch, to switch between HHVM or the Zend Engine.

Off course, this is just a loud thinking. I wonder what the core devs have to say about this.

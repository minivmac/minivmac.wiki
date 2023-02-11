# ToDo List

This is a loose accumulation of things i want to change in the source code over time

* Soley focus on the SDL2 version and possibly drop all other interfaces
    * They don't offer any huge advantage over SDL2 in most cases
    * Reduce maintainence complexity
* Focus on the desktop platforms common nowadays
    * Windows, Macintosh, Linux
    * Don't do things that break buildability on more rare platforms which have SDL2 (BSDs, Haiku, ...)
    * Remove legacy constructs used on obsolete platforms like classic Macintosh
* Use a more modern build system 
    * Don't rely on the setup_t, setup.sh mechanism anymore
* Be more dynamic and use a configuration file for options
    * Long term
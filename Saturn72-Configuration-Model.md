Configuration is at the heart of any application and is at the core of the mechanism of creating configurable code.
Most functional components requires some sort of configuration whether if it is `Entity framework` connection string data, `log4net` log levels and loggers, `Owin` settings we may find the requirement in configuration mechanism in every functional executor we embrace to our domain.

Relying on application's `App.config` file is possible (and supported by Saturn72 configuration mechanism), but overtime as your application grows you will find it is hard to mange all the configuration nodes in your `App.config` as it seem "dangerous" to remove, edit the elements in this file.


* crate small configuration sections
* configuration vs. settings ==> configuration is fixed from app start till dispose
* Loaded at app startup
* config sections and config Map
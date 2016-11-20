The debug mode is used by Acquized and other developers of the plugin to find out more about the behaviour of new features and the resolving of bugs and issues. ProjectRetile is using the `Slf4j` logger, which makes enabling the debug mode not really difficult.

### BungeeCord 1.7 - 1.11
To enable the debug mode of ProjectRetile start the BungeeCord jar using the `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug
` parameters. The example start command would then be:   
```bash
java -Xms512M -Xmx2G -jar BungeeCord.jar -Dorg.slf4j.simpleLogger.defaultLogLevel=debug
```

### Future versions of BungeeCord
> This doesn't works in the latest BungeeCord build.

The future version of BungeeCord is meant to be, if [this](https://github.com/SpigotMC/BungeeCord/pull/1877) Pull Request will be merged into BungeeCord itself. It enables the Log4j logger which allows the changing of the debug mode programmatically. As soon as this Pull Request was merged, the `/retile debug` command can be used to enable the debug mode.
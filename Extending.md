The primary reason for extending is to create providers for logging frameworks that aren't supported transparently or to be adapted to a different interface.

To do so your consumer must implement `YourLib.Logging.ILogger`. See [this gist](https://gist.github.com/damianh/fa529b8346a83f7f49a9#file-liblogmsowinlogging-cs-L23-L72) as example, or any of the built-in framework loggers as examples.




## Configuration and AppSettings

Instead of building verbose nested XML configSection classes our preference is to instead store structured configuration in Web.config's `<appSetting/>` which can still express rich config graphs but in a much more human-friendly and manageable way.

ServiceStack's pluggable `IAppSettings` is a cleaner alternative for storing your Application structured configuration, providing a high-level API to read your Web.config's `<appSetting/>` values into a `List`, `Dictionary` or your own clean Custom POCO Types using the human friendly [JSV format](https://github.com/ServiceStack/ServiceStack.Text/wiki/JSV-Format). 

```csharp
public interface IAppSettings
{
    bool Exists(string key);

    void Set<T>(string key, T value);
    
    string GetString(string name);

    IList<string> GetList(string key);

    IDictionary<string, string> GetDictionary(string key);

    T Get<T>(string name, T defaultValue);
}
``` 

Benefits over existing Configuration API include the ability to store rich data structures in appSettings values, more succinct access to typed data and since its an interface it's decoupled from .NET Configuration classes smf can easily be swapped to source your configuration from an different sources without a rewrite, e.g. from a text file or central DB.

### Example Usage

```xml
<appSettings>
    <add key="LastUpdated" value="01/01/2012 12:00:00" />
    <add key="AllowedUsers" value="Tom,Mick,Harry" />
    <add key="RedisConfig" 
         value="{Host:localhost,Port:6379,Database:1,Timeout:10000}" />
</appSettings>
```

Reading the above configuration in code:

```csharp
IAppSettings appSettings = new AppSettings();
DateTime lastUpdate = appSettings.Get<DateTime>("LastUpdated");
IList<string> allowedUsers = appSettings.GetList("AllowedUsers");
RedisConfig redisConf = appSettings.Get<RedisConfig>("RedisConf");

//use default value if no config exists
var searchUrl = appSettings.Get("SearchUrl", "http://www.google.com"); 
```

The last default value provides a convenient way to maintain workable default options in code (allowing re-use in Unit/Integration tests) whilst still being overridable in the **Web.config** when you need to.

## Multi AppSettings

new `MultiAppSettings` AppSettings provider enables reading configuration from multiple configuration sources.

### Example Usage 

The example below creates a cascading configuration that first checks Environment variables, then looks in a local `~/appsettings.txt` plain-text file before falling back to `Web.config`: 

```csharp
AppSettings = new MultiAppSettings(
    new EnvironmentVariableSettings(),
    new TextFileSettings("~/appsettings.txt".MapHostAbsolutePath()),
    new AppSettings());
```

## OrmLite AppSettings

`OrmLiteAppSettings` provides an alternative read/write API that lets you maintain your applications configuration in any [RDBMS back-end OrmLite supports](https://github.com/ServiceStack/ServiceStack.OrmLite/#download). It works like a mini Key/Value database in which can store any serializable value against any key which is maintained into the simple Id/Value `ConfigSettings` table.

### Usage

Registration just uses an OrmLite DB Factory, e.g:

```csharp
container.Register(c => 
    new OrmLiteAppSettings(c.Resolve<IDbConnectionFactory>()));
//Create the ConfigSettings table if it doesn't exist
container.Resolve<OrmLiteAppSettings>().InitSchema(); 
```

It then can be accessed like any [AppSetting APIs](https://github.com/ServiceStack/ServiceStack/blob/master/tests/ServiceStack.Common.Tests/Configuration/AppSettingsTests.cs). The example below reads the `MyConfig` POCO stored at `config` otherwise use default value if it doesn't exist: 

```csharp
var config = appSettings.Get("config", 
    new MyConfig { Key = "DefaultValue" });
```

In addition to the AppSettings read-only API's, it also supports writing config values , e.g:

```csharp
var latestStats = appSettings.GetOrCreate("stats", 
    () => statsProvider.GetLatest());
```

## EnvironmentVariableSettings

The new `EnvironmentVariableSettings` AppSettings provider to source configuration from Environment variables:

```csharp
var appSettings = new EnvironmentVariableSettings("~/app.settings".MapHostAbsolutePath());
```

## TextFileSettings

The `TextFileSettings` lets you read your Applications configuration in a plain-text file, which can easily be overridden with custom environment settings as part of the CI deployment process, providing a nice alternative to custom Web.config configurations.

### Example Usage

To use just provide the path to the plain-text file that contains the app-settings: 

```csharp
var appSettings = new TextFileSettings("~/app.settings".MapHostAbsolutePath());
```

### TextFile Format

Each appSetting is on a new line with the **Key** and **Value** separated by a space:

    {Key} {Value}\n

> The delimiter can be changed in the constructor e.g. new TextFileSettings(path,delimiter:": ");

### Extract key / value settings from text file

Under the hood TextFileSettings uses the ParseKeyValueText extension method to extract key / value data from a string, e.g: 

```csharp
var configText = @"
# comments starting with '#' and blank lines are ignored

StringKey string value
IntKey 42
ListKey A,B,C,D,E
DictionaryKey A:1,B:2,C:3,D:4,E:5
PocoKey {Foo:Bar,Key:Value}";

Dictionary<string, string> configMap = 
    configText.ParseKeyValueText(delimiter:" ");
```

When combined with the existing `DictionarySettings`, enables a rich, simple and clean alternative to .NET's App.config config section for reading structured configuration into clean data structures, e.g:

```csharp
IAppSettings settings = new DictionarySettings(configMap);

string value = settings.Get("StringKey");

int value = settings.Get("IntKey", defaultValue:1);

List<string> values = settings.GetList("ListKey");

Dictionary<string,string> valuesMap = settings.GetDictionary("key");

MyConfig config = settings.Get("key", new MyConfig { Key = "default"});
```
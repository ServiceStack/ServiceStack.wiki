## ServiceStack pre-release MyGet Feed

Our interim pre-release NuGet packages first get published to [MyGet](https://www.myget.org/).

Instructions to add ServiceStack's MyGet feed to VS.NET are:

  1. Go to `Tools -> Options -> Package Manager -> Package Sources`
  2. Add the Source `https://www.myget.org/F/servicestack` with the name of your choice, e.g. _ServiceStack MyGet feed_

![NuGet Package Sources](http://i.imgur.com/bEu5yLs.png)

After registering the MyGet feed it will show up under NuGet package sources when opening the NuGet package manager dialog:

![NuGet Package Manager](http://i.imgur.com/ZvEFaJy.png)

Which will allow you to search and install pre-release packages from the selected MyGet feed.

> Note: If you've already packages with the **same version number** from MyGet previously installed, you will need to manually delete the NuGet `/packages` folder for NuGet to pull down the latest packages.
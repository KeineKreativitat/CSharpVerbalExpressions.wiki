**We used AppVeyor as CI platform.**

To integrate the AppVeyor first of all we added the AppVeyor to the GitHub then to the repository.

After the first try to build the project, we found an issue, that it had many errors with missing namespaces.

To solve this issue, we needed to add the used NuGet package to the NuGet feed, but it took time to find the way to do it.
Finally we found the solution which was to add a pre-build command to the process pipeline, which was: nuget restore
With this command everything went well.

So we could finish the integration.
# How to Contribute

I'm always looking for people to help contributing, below is some documentation on how to do that and some 'rules' to follow.

# Development

## Tools Required

- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/older-downloads/) or [higher](https://visualstudio.microsoft.com/downloads/)
- [Git](https://git-scm.com/downloads) 
- [Github Desktop](https://github.com/apps/desktop) (optional)
- [Docker](https://docs.docker.com/desktop/setup/install/windows-install/)
- [dotnet-project-licenses](https://www.nuget.org/packages/dotnet-project-licenses)
- [.NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) 

I use the Enterprise version of Visual Studio, but Community should also work without an issue.

## Getting Started

1. Fork MyFicDB on GitHub
2. [Clone the repository onto your local machine](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
3. Open in Visual Studio and all the NuGet Packages to restore
4. Build the project in Visual Studio, ensure the start up project is set to MyFicDB.Web
5. Debug (F5) the project in Visual Studio via Docker Compose
6. The app should now be available at http://localhost:8080

## Contributing 

If you are adding a new feature that has already been requested, ensure you comment on the GitHub Issue so work isn't duplicated and it can be assigned to you.  If you want to add a feature that hasn't already been raised, please raise an issue first. 

If it's a feature that is going to take a while, ensure you are making frequent pull-requests so code can be reviewed and people can see it's still being worked on!

Add tests to the relevant project, the options are: `MyFicDB.Web.IntegrationTests`, `MyFicDB.Core.UnitTests`, `MyFicDB.Exporter.UnitTests`

Ideally one Bug Fix/Feature Requests per a pull-request, this just keeps things tidy and easy to understand what's being changed and why.

There is an `.editorconfig`, ensure you have it also and don't change it.  If you think things should be changed in it, open a Github Issue with "editorconfig change request" and we can discuss.

## Pull Requests

Only pull request to the default branch, whatever that may be currently. 

Ensure that the PR has a meaningful branch name, examples:

- new-feature (acceptable)
- feature-{feature-name} (great!)
- bug-fix (acceptable)
- fix-{bug-issue} (great!)
- patch (bad)
- develop (even worse)
- pr-1 (don't even consider it)

Before creating a pull request, ensure that all tests run successfully.  If you had a new feature, ensure tests are added. 

## Helpful Commands

Below is a list of helpful commands if you plan to build from source or create your own fork.

### Build Script (Windows)

There is a script within the repo called 'build.ps1' which will allow you to do the followings things

- Generate the licences.json (required)
- Run tests (required)
- Set version, image name and registry location (required)
- Push to docker hub (optional)
- Set the created image as latest (optional)
- Enable tests coverage report (optional)

The below command will **Generate licences.json**, **Run tests**, set the **Version** and tag it as 0.0.1, set the ImageName to MyFicDB and push it to lyeuhm/myficdb.

```
.\build.ps1 -Version 0.0.1 -ImageName myficdb -RegistryImage lyeuhm/myficdb -Push
```

The below command will **Generate licences.json**, **Run tests**, set the **Version** and tag it as 0.0.1 and latest, set the ImageName to MyFicDB and push it to lyeuhm/myficdb and run tests with coverage reporting 

```
.\build.ps1 -Version 0.0.1 -ImageName myficdb -RegistryImage lyeuhm/myficdb -Push -Latest -Coverage
```


### Generate License File

This command generates the licences.json file that is required for showing all third-party packages used within MyFicDB on `/system/licences`.

Before running the command, ensure that you have `dotnet-project-licenses` installed globally, you can get the install command [here](https://www.nuget.org/packages/dotnet-project-licenses).

```
dotnet-project-licenses --input MyFicDB.sln --output-directory MyFicDB.Web/wwwroot/licences --outfile licences.json
```

This gets ran during build, but this means you can manually run it as well if you want to.

### Run Tests
 
I am awful at writing test code, but for what exists, you can run it below. This is required to run successfully before any pull-requests are merged.

```
dotnet test MyFicDB.sln
```

Run this to test AND check code coverage

```
dotnet test MyFicDB.sln --collect:"XPlat Code Coverage" --settings coverlet.runsettings
```

### Create Migration

This command is how you create migrations in the event that you modify any of the models, such as Actor.cs to add more actor properties.

```
dotnet ef migrations add DevCreate34 --project MyFicDB.Core --startup-project MyFicDB.Web
```

### Run Database Update

This command is how you update the database to apply any migrations that you may have created above.

```
dotnet ef database update --project MyFicDB.Core --startup-project MyFicDB.Web
```
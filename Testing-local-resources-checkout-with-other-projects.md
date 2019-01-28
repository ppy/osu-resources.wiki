A useful shell script to remove a nuget reference to framework and replace with a local checkout (at the same directory depth as your project).

```shell
CSPROJ="osu.Game/osu.Game.csproj"

dotnet remove $CSPROJ package ppy.osu.Game.Resources;
dotnet sln add ../osu-resources/osu.Game.Resources/osu.Game.Resources.csproj
dotnet add $CSPROJ reference ../osu-resources/osu.Game.Resources/osu.Game.Resources.csproj
```
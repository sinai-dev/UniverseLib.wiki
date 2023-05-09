## Using the NuGet package
To use UniverseLib, add the NuGet Package(s) to your project.

UniverseLib has two NuGet packages: 
* [rainbowblood.UniverseLib.Mono](https://www.nuget.org/packages/rainbowblood.UniverseLib.Mono) for Mono builds
* [rainbowblood.UniverseLib.IL2CPP](https://www.nuget.org/packages/rainbowblood.UniverseLib.IL2CPP) for IL2CPP builds

If your mod only targets either IL2CPP or Mono (but not both), simply add a reference to the relevant NuGet package, the rest of this article is not applicable to you.

## Universal Mono+IL2CPP projects

If you are building a mod which targets both Mono and IL2CPP, you will need separate build configurations for each target.

For dotnet SDK-style projects, simply put each `PackageReference` in conditional `ItemGroup`s. This example is assuming your build configurations are called `IL2CPP` and `Mono`, change that as needed.

```xml
<!-- IL2CPP NuGet -->
<ItemGroup Condition="'$(Configuration)'=='IL2CPP'">
    <PackageReference Include="rainbowblood.UniverseLib.IL2CPP" Version="1.*" />
</ItemGroup>
<!-- Mono NuGet -->
<ItemGroup Condition="'$(Configuration)'=='Mono'">
    <PackageReference Include="rainbowblood.UniverseLib.Mono" Version="1.*" />
</ItemGroup>
```
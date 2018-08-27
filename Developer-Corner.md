## Do you want your plugin to have its own custom server name variables?  If so it is very simple.
1. Add this plugin's .dll as a reference in your project.

2. Create a method that returns a string, this will be the value that your custom var will show in the server name.

3. Use below code to register your var.
```csharp
if (PluginManager.Manager.FindEnabledPlugins("ServerNameVars").Count > 0){
    Smod.TestPlugin.addCustomVar("name", yourmethod, plugin); 
}
```
Name will be surrounded like `$[name]` at the end but the name you enter should be what you want it to say inside the [], this is what will be replaced in the server name by the return of your function.  Replace yourmethod with the name of your string returning method **dont include the ()**.  Replace plugin with the reference to your plugin, if your putting it in your main class change it to `this`, otherwise `plugin` should work if your using the standard smod plugin design template.
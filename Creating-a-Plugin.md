Create More Machines uses the annotation to find your mod plugin class.
### Required
```ModCMMPlugin.java```
```java
@CMMPlugin
public class ModCMMPlugin implements ICMMPlugin{
    //optional
    public boolean shouldLoad(){
        //If the plugin needs to rely on other optional mods
        boolean isLoaded = !LoadingModList.get().getMods().stream().filter(info -> info.getModId().equals(modid)).toList().isEmpty()
        return isLoaded;
    }

    //required
    public void registryRegistrate(){
        //Register an existing CreateRegistry into the plugin
        //CMMTier.of();

       //Register a CreateRegistry with mod id as namespace to this plugin
       //CMMTier.createRegistrate(modid)
    }

    //optional
    public void registryTiers(){
        //example
        CMMTier.create(CreateMoreMachines.makeId("brass"))
                .fromConfig(CMMConfig.BRASS)
                .defaultRenderer();
    }

    //optional
    public void registryPartialModels(){
        //Register custom partial models
        //CMMPartialModelsRegistry.registry(tier,type,models)
    }

    //optional
    public void onRegister(){
        //At the beginning stage of registration, it will be executed
    }

    //optional
    public void onPostRegister(){
        //It will be executed towards the end of registration
    }

}
```

### Optional
```YourModClient.java```
```java
@Mod(value = modid, dist = Dist.CLIENT)
public class YourModClinet {
    public YourModClinet (IEventBus modEventBus) {
        modEventBus.addListener(YourModClinet::clientInit);
    }

    @SuppressWarnings("deprecation")
    public static void clientInit(FMLClientSetupEvent event){
        //If your newly added type requires a special rendering type
        ItemBlockRenderTypes.setRenderLayer(block, rendertype);
    }
}
```

### Add new Tier for known advanced machines
## Need after version 2.0!!!
in ```startup_script```
```javascript
CMMEvent.registryTier(event =>{
    // id, itemCapability, fluidCapability, processingMultiple, deployerProcessingMultiple, mechanicalPressImpact, mechanicalMixerImpact, deployerImpact
    event.add("test_tier", 1024, 1600, 16, 8, 128, 64, 32)
})
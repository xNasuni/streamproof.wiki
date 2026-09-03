# Welcome to the Streamproof Dev wiki!

For Mod users visit the [User wiki](https://github.com/xNasuni/Streamproof/wiki)

You can embed the Streamproof API by adding this to gradle.
```gradle
repositories {
    maven { url = "https://api.modrinth.com/maven" }
}

dependencies {
    // include is required to embed the api that uses reflection at runtime into your mod
    // modImplementation is not used because this api is just java code, nonfabric
    include(implementation("maven.modrinth:streamproof:0.3.0:api"))
}
```

You must add your Unique IDs to the system before you use the API. You can not remove them at runtime.
If you want to stop using an ID whether that be from updating your mod or deprecating a feature, just stop calling `add` on it.

```java
// ID must be registered before used
StreamproofAPI.add(String id, String label, ComponentCategory category, boolean defaultStreamproof)

// For rendering that uses DrawContext/GuiGraphics/RenderCommandQueue
StreamproofAPI.begin(String id)
StreamproofAPI.end(String id)

// For rendering that immediately draws to the framebuffer or VertexConsumerProvider (can't be batched, needs to be split if batched)
StreamproofAPI.beginImmediate(String id)
StreamproofAPI.endImmediate(String id)

// Binds target FBO regardless of ID's streamproof status
StreamproofAPI.start(RenderTarget target)
StreamproofAPI.stop(RenderTarget target)
```
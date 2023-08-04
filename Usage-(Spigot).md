# Add as a dependency

## Shade

```xml
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-bundle</artifactId>
    <version>VERSION</version>
</dependency>
```

Add dependencies for default hologram providers

```xml
<!-- Holographic Displays -->
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-holographicdisplays</artifactId>
    <version>VERSION</version>
</dependency>

<!-- DecentHolograms -->
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-decentholograms</artifactId>
    <version>VERSION</version>
</dependency>

<!-- CMI -->
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-cmi</artifactId>
    <version>VERSION</version>
</dependency>

<!-- Fancy Holograms -->
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-fancyholograms</artifactId>
    <version>VERSION</version>
</dependency>

<!-- Vanilla -->
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-vanilla</artifactId>
    <version>VERSION</version>
</dependency>
```

It's _recommended_ to **relocate** the package when shading to your plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.2.4</version>
    <configuration>
        <relocations>
            <relocation>
                <pattern>me.hsgamer.unihologram</pattern>
                <shadedPattern>YOUR_PACKAGE.unihologram</shadedPattern>
            </relocation>
        </relocations>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Make sure to add these lines to your **plugin.yml**

```yaml
softdepend:
  - DecentHolograms
  - HolographicDisplays
  - CMI
  - FancyHolograms
```

## Plugin

```xml
<dependency>
    <groupId>me.hsgamer</groupId>
    <artifactId>uni-hologram-spigot-plugin</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```

Make sure to add these lines to your **plugin.yml**

```yaml
depend:
  - UniHologram
```

# Basic Usage

```java
// Create a hologram provider
SpigotHologramProvider provider = new SpigotHologramProvider();
```

```java
// Get the provider from the UniHologram plugin
SpigotHologramProvider provider = JavaPlugin.getPlugin(UniHologramPlugin.class).getProvider();
```

```java
// Create & Initialize the hologram
Hologram<Location> hologram = provider.createHologram("test", location);
hologram.init(); // Important

// Hologram methods
hologram.addLine(new TextHologramLine("This is a fancy line"));
hologram.setLine(new TextHologramLine("This is another line"));
hologram.insertLine(0, new ItemHologramLine(new ItemStack(Material.STONE)));
hologram.removeLine(1);
hologram.setLines(Arrays.asList(
  new ItemHologramLine(new ItemStack(Material.STONE)),
  new TextHologramLine("&f&lThis is a mysterious stone"),
  new TextHologramLine("&c&lYou cannot touch it")
));

// Visibility methods
if (hologram instanceof PlayerVisibility) {
  PlayerVisibility visibility = (PlayerVisibility) hologram;
  visibility.hideAll();
  visibility.showAll();
  visibility.hideTo(player);
  visibility.showTo(player);
  if (visibility.isVisible(player)) System.out.println("He can see the hologram");
}

// Clear/Delete the hologram
hologram.clear();
```
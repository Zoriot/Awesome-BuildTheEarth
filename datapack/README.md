# Height Datapacks

This directory contains the various versions of the datapack used by **[T+-](https://github.com/BTE-Germany/TerraPlusMinus)**.

The datapacks modify only the Overworld dimension settings:

- `min_y`: `-64`
- `height`: `2096`
- `logical_height`: `2032`

No other properties are currently changed. Each datapack only contains the modified `overworld.json`.

## Generating a datapack for another Minecraft version

If you need a version that isn't included here, you can generate it yourself. For older versions you can also check out an older revision, because we remove older versions from this repository to keep it clean.

## Via Dimension Type Generator

Open the [Dimension Type Generator](https://misode.github.io/dimension-type/) and select the Minecraft version you want, then the preset Overworld. Then, modify the following values:

- `Min y` → `-64`
- `Height` → `2096`
- `Logical height` → `2032`

### Manual method

1. Follow the Minecraft Wiki guide:
   https://minecraft.wiki/w/Tutorial:Running_the_data_generator
2. After running the data generator, locate:
   ```
   data/minecraft/dimension_type/overworld.json
   ```
3. Modify the following values:
    - `min_y` → `-64`
    - `height` → `2096`
    - `logical_height` → `2032`
4. Place the modified file into a datapack with the correct `pack.mcmeta`.

You can find the required `pack_format` values here:
https://minecraft.wiki/w/Data_pack#Pack_format

#### Obtaining older server jars

To run the data generator for older Minecraft versions, you can download server jars from:

- https://minecraft.wiki/w/Server.jar
- https://mcversions.net/

## Usage

Minecraft servers can load datapacks directly from a folder — no ZIP archive is required. You can also download the datapacks from the links below.

## Available datapacks

- [**1.21.11**](https://GitFolderDownloader.github.io/?=https://github.com/Zoriot/Awesome-BuildTheEarth/tree/main/datapack/1.21.11&name=height-datapack-1.21.11)

- [**26.3**](https://GitFolderDownloader.github.io/?=https://github.com/Zoriot/Awesome-BuildTheEarth/tree/main/datapack/26.3&name=height-datapack-26.3)

- [**26.4**](https://GitFolderDownloader.github.io/?=https://github.com/Zoriot/Awesome-BuildTheEarth/tree/main/datapack/26.4&name=height-datapack-26.4)

## Alternative: Maximum world height

The datapacks in this directory do **not** use the lowest possible starting height. This configuration is suitable for most servers and strikes a good balance between performance and available build height.

If you want the maximum datapack-supported build height instead, you can either:

- use the [**Higher Heights** datapack](https://modrinth.com/datapack/higher-heights-datapack)
- or modify `overworld.json` yourself to:
   - `min_y`: `-2032`
   - `height`: `4064`
   - `logical_height`: `4064`

This increases the Overworld build range to **y = -2032 to 2031** (4064 blocks total).

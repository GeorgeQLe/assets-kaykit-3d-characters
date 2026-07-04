# assets-kaykit-3d-characters

KayKit 3D characters, rigs, animation sets, skeletons, and mystery monthly characters

## Stats

- **Total assets**: 2080
- **License**: CC0-1.0
- **Source**: [KayKit / Kay Lousberg](https://kaylousberg.itch.io/)
- **Collection**: The Complete KayKit Collection v6

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| KayKit Adventurers 2.0 | 503 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |
| KayKit Character Animations 1.1 | 49 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |
| KayKit Mystery Monthly Series 4 | 514 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |
| KayKit Mystery Monthly Series 5 | 432 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |
| KayKit Mystery Monthly Series 6 | 423 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |
| KayKit Skeletons 1.1 | 159 | CC0-1.0 | [Link](https://kaylousberg.itch.io/) |

## Structure

```
assets-kaykit-3d-characters/
├── assets/kaykit/   # Organized by source pack
├── previews/        # Pack preview images
├── LICENSES/        # Original license text
├── docs/            # Collection changelog and source links
├── manifest.json    # Machine-readable asset index
├── tags.json        # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kaykit-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kaykit/<pack>/...",
  "preview": "previews/<pack>/contents.png",
  "source": "KayKit <Pack Name>",
  "sourceUrl": "https://kaylousberg.itch.io/",
  "license": "CC0-1.0",
  "tags": ["3d", "kaykit", "..."],
  "fileType": "fbx|obj|gltf|png|blend|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero). Credit to "Kay Lousberg, www.kaylousberg.com" is appreciated by the creator but not required. See `LICENSES/KayKit-CC0-License.txt` for the original license text included with the collection.

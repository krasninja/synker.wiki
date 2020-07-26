In general for application there are two main configuration options for export, import and sync commands.

- **`-p, --profiles`**. Profiles. This is the file or directory where application options profiles are placed. Example:

  - `/home/ivan/ydisk/share/synker/profiles.yaml`. The configuration will be loaded from the specific YAML file.
  - `/home/ivan/ydisk/share/synker/`. The configuration will be loaded from all YAML files in directory.

- **`-b, --bundles`**. Bundles directory. The is the directory where all bundle archives are stored. Example.

  - `/home/ivan/ydisk/share/synker/bundles`. The specific directory will be used.

  If not set the first profiles directory will be used. By default we use the same directory where we have first profiles configuration file or directory.

## Commands

### `export`

Export new settings into target bundles folder.

### `import`

Import new settings from target bundles folder.

### `sync`

Combines export and import.

### `clean`

Clean bundle directory.

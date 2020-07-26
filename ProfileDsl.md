The Synker Domain Specific Language (DSL) allows to write rule to specify how application settings are stored. The YAML itself is the array of profiles. Every profile has general properties and list of targets. Target specifies a set of files (usually) to be added to a bundle. The general properties are:

| Property | Is Required | Type | Description |
| --- | --- | --- | --- |
| id | yes | *string* | Profile identifier. It is shown in logs and should be unique. The identifier is used to generate bundle name. |
| name | yes | *string* | Short profile (application) name. |
| description | no | *string* | Application description. |
| targets | yes | *Target[]* | Targets. |

Here is an example:

```yaml
# Custom
- id: test
  name: Test Profile
  targets:
  - type: add-files-to-bundle
    id: settings
    win:base-path: D:/temp/
    linux:base-path: /temp/
    files:
      - ~/test.txt
```

The profile specifies to sync file `text.txt` in directory `D:/temp/` in Windows or `/temp/` in Linux.

## General Target Options

Every target must have `type` to specify target type (see below). Depends on type every target has its own layout.

| Property | Is Required | Type | Description |
| --- | --- | --- | --- |
| type | yes | *string* | Target type. See full list below. |
| id | no | *string* | Optional target identifier. Usually needs for internal used. Appears in logs and used to format bundle. |
| conditions | no | *Condition[]* | The list of conditions that must meet to run the target. |

## Operation System Prefix

A property can be applied depends on current user operation system. For example `base-path: /home/my-app` settings will be the same for every operation system. However, in Linux and Windows there can be different options. To make it different use prefix with colon. The settings will not be applied on profile load on Windows if there is `linux:` prefix. There are following prefixes available;

- `win`. Windows operation system. There are more specific options.
  - `winx86` for x86 platform;
  - `winx64` for x64 platform;
  - `winarm32` for ARM x32 platform;
  - `winarm64` for ARM x64 platform;
- `linux`. Linux operation system. There are more specific options.
  - `linuxx86` for x86 platform;
  - `linuxx64` for x64 platform;
  - `linuxarm32` for ARM x32 platform;
  - `linuxarm64` for ARM x64 platform;
- `macos` for macOS operation system.

## String Replacers

You can specify special string replaces in profile setup. The general format is `${name:arg1:arg2}`. There are following replacers available:

- `folder`. The special system defined folders.
  - `ApplicationData`. The directory that serves as a common repository for application-specific data for the current roaming user. Example: `C:\Users\ted\AppData\Roaming`.
  - `CommonApplicationData`. The directory that serves as a common repository for application-specific data that is used by all users. Example: `C:\ProgramData`.
  - `CommonProgramFiles`. The directory for components that are shared across applications. Example: `C:\Program Files (x86)\Common Files`.
  - `System`. The System directory. Example: `C:\WINDOWS\system32`.
  - `UserProfile`. The user's profile folder. Example: `C:\Users\ted`.
- `env`. Put environment variable.

## Targets

### `add-files-to-bundle`

The target adds the specific files to a bundle.

| Property | Is Required | Type | Examples | Description |
| --- | --- | --- | --- | --- |
| base-path | yes | *string* | `D:\test\`, `${folder:ApplicationData}\Code\`, `~/config/test/` | The base path of all setting files within target. |
| files | yes | *string[]* | `~/ConEmu.xml` | The files patterns to be added to bundle. It should use relative path to `base-path`. |
| skip-if-not-exists | no | *bool* | `yes` | Do not stop bundle processing if specific files do not exist. |
| exclude-patterns | no | *string[]* | `.temp$` | Regular expression patterns. If full file name (path plus file name) matches the pattern then the file will not be added to a bundle |

## Conditions

### `check-files-existence`

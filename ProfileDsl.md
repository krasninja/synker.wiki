The Synker Domain Specific Language (DSL) allows to write rule to specify how application settings are stored. The YAML itself is the array of profiles. Every profile has general properties and list of targets. The general properties are:

| Property | Is Required | Description |
| --- | --- | --- |
|id|yes|Profile identifier.|

```yaml
# Custom
- id: test
  name: Test Profile
  targets:
  - type: add-files-to-bundle
    id: settings
    win:base-path: D:/temp/
    files:
      - ~/test.txt
```

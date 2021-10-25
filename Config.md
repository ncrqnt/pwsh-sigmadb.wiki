The `config.yml` contains some basic configurations (e.g. database file path, export folder, etc.).

The file is currently (v0.3.1) structured in 5 sections: "Files", "Folders", "RuleSettings", "ExportToElastic" and "CaseSensitivity". What they mean should be self-explanatory. \
The default `config.yml` looks like this:
```yaml
# File locations
Files:
  Database: '.\sigmadb\database.db'

# Folder locations
Folders:
  Root: '.\sigmadb'
  Rules: '.\sigmadb\rules'
  Exports: '.\sigmadb\exports'

# Rule specific settings
RuleSettings:
  CustomTags:             # Rules with custom tags are ignored during update process
    - custom

# Export settings for elasticsearch
ExportToElastic:
  Enabled: false
  URL: <hostname:port>    # elasticsearch url and port

# Case-sensitivity settings
CaseSensitivity:
  Enabled: false
  Mode: lowercase         # currently supported: 'lowercase', 'uppercase' / default: 'lower'
  AllFields: false        # if true all fields are transformed, else only the listed under 'Fields'
  Fields:
    - process.name
    - host.name
    - user.name
```

| Config                      |   Type   | Description                                                                                                                                                 |
| --------------------------- | :------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Files.Database`            |  string  | Path to database file                                                                                                                                       |
| `Folders.Root`              |  string  | Root folder                                                                                                                                                 |
| `Folders.Rules`             |  string  | Rules folder (local copy of the original rule)                                                                                                              |
| `Folders.Exports`           |  string  | Default export folder for [`Export-SigmaRule`](https://github.com/ncrqnt/pwsh-sigmadb#export-sigmarule)                                                     |
| `RuleSettings.CustomTags`   |  array   | Tags which are indicating a custom/self-written rule (excluding them from updates)                                                                          |
| `ExportToElastic.Enabled`   |   bool   | Enabled automatic import of the export to elasticsearch (see [`Export-SigmaRule`](https://github.com/ncrqnt/pwsh-sigmadb#export-sigmarule))                 |
| `ExportToElastic.URL`       |  string  | Hostname and Port of the elasticsearch instance                                                                                                             |
| `CaseSensitivity.Enabled`   |   bool   | Enables normalization either in lowercase or uppercase                                                                                                      |
| `CaseSensitivity.Mode`      |  string  | Either 'lowercase' or 'uppercase' for normalization                                                                                                         |
| `CaseSensitivity.AllFields` |   bool   | If true, normalize all fields. Else only the defined fields in `CaseSensitivity.Fields`                                                                     |
| `CaseSensitivity.Fields`    | string[] | String array of fields which should be normalized (if possible: use field names/mappings defined by sigma in the config files (`sigma/tools/config/*.yml`)) |
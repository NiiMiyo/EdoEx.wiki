After you have a working EdoEx installation on your system you will need to do some additional steps for a better experience (If you never dealt with [YAML](https://yaml.org/) or a terminal before, is recommended that you study the basics of both subjects. You will only need the basics in order to use EdoEx).

First, add the folder you installed EdoEx into your PATH. You can search how to do this according to your system. This will enable you to run commands easily.

Now you can change the `gamedir` property on `edoex.config.yaml` to the folder you have EDOPro installed (for example, `C:/ProjectIgnis`). This can be configured independently for each expansion. This is important for the `edoex sync` command.


An example edoex.config.yaml file, replace gamedir:
```yaml
gamedir: $FilePath
simulator: edopro
```

### Schemas

The installation folder contains a `schemas` subfolder with [JSON Schemas](https://json-schema.org) for your files. Some IDEs and Text Editors support JSON Schemas for YAML files, if that is the case for you, is highly recommended that you apply the schemas in your editor. They will help you to always fill your YAML files correctly.

- `card_schema.json` should apply to any `.yaml` file inside a `cards` directory (`cards/**/*.yaml`).
- `meta_schema.json` should apply to any `.yaml` file inside a `meta` directory (`meta/**/*.yaml`).
- `config_schema.json` should apply only to `edoex.config.yaml` in the root of your project.

With this done, EdoEx is at its full potential and you can now start [[Creating your first expansion]]!
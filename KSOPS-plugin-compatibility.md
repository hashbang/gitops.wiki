Due to issues with go's plugin system, its sometimes easier to workaround KSOPS with a [kustomize exec plugin](https://kubernetes-sigs.github.io/kustomize/guides/plugins/execpluginguidedexample/).

Save the following as `~/.config/kustomize/plugin/viaduct.ai/v1/ksops/ksops`:

```shell
#!/bin/bash

yq -r '.files[]' "$1" | while read file; do
	echo "---"
	sops -d "$file"
done
```
# command to execute
```
$: helmfile diff
```

### output
```
Skipping refresh for chart at /home/user/.cache/helmfile/karpenter/karpenter-crd/1.9.0 (shared cache, another process may be using it; run 'helmfile cache cleanup' to force refresh)
Updating repo
in ./helmfile.yaml.gotmpl: [updating repo: command "/home/user/bin/helm" exited with non-zero status:

PATH:
  /home/user/bin/helm

ARGS:
  0: helm (4 bytes)
  1: repo (4 bytes)
  2: update (6 bytes)

ERROR:
  exit status 1

EXIT STATUS
  1

STDERR:
  Error: no repositories found. You must add one before updating

COMBINED OUTPUT:
  Error: no repositories found. You must add one before updating]
```
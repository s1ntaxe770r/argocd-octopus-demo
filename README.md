# argocd-octopus-demo

Demo manifests for an Argo CD `Application` managed by Octopus Deploy via the [Argo CD Gateway](https://octopus.com/docs/argo-cd).

## Layout

```
.
├── application.yaml      # the Argo CD Application (apply once to the cluster)
└── manifests/
    └── app.yaml          # workload Argo CD reconciles from this repo
```

The `Application` carries Octopus scoping annotations so the gateway knows which Octopus project and environment this app belongs to:

```yaml
annotations:
  argo.octopus.com/project.argo-demo-source: argo-demo
  argo.octopus.com/environment.argo-demo-source: development
```

The suffix `.argo-demo-source` matches `spec.source.name`.

## Apply

```bash
kubectl apply -f application.yaml
```

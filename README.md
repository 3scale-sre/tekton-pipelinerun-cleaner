# Tekton Pipelun Cleaner

A simple bash script running in the 3scale Soyuz CI image (`quay.io/3scale-sre/soyuz`, `bash` + `kubectl`) to clean up completed pipeline runs, keeping up to `NUM_TO_KEEP` instances for each Pipeline.

```bash
...
- name: kubectl
  image: quay.io/3scale-sre/soyuz@sha256:f94ac0aaee1b6627f9d71b097d460f9631f2f3bf36b9b95e9d95322db0b1073a
  env:
    - name: NUM_TO_KEEP
      value: "3"
  command:
    - /bin/bash
    - -c
    - >
      while read -r PIPELINE; do
        while read -r PIPELINE_TO_REMOVE; do
          test -n "${PIPELINE_TO_REMOVE}" || continue;
          kubectl delete ${PIPELINE_TO_REMOVE} \
              && echo "$(date -Is) PipelineRun ${PIPELINE_TO_REMOVE} deleted." \
              || echo "$(date -Is) Unable to delete PipelineRun ${PIPELINE_TO_REMOVE}.";
        done < <(kubectl get pipelinerun -l tekton.dev/pipeline=${PIPELINE} --sort-by=.metadata.creationTimestamp -o name | head -n -${NUM_TO_KEEP});
      done < <(kubectl get pipelinerun -o go-template='{{range .items}}{{index .metadata.labels "tekton.dev/pipeline"}}{{"\n"}}{{end}}' | uniq);
```

## Deployment

```bash
# rbac
kubectl apply -f rbac.yaml
# cronjob
kubectl apply -f cronjob.yaml
```

## Notes

- Related to https://github.com/tektoncd/experimental/issues/479

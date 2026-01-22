# Bonfire commands

## IDP
### Running IDP in ephemeral from local deployment files with specificed components while rules-processing is pulled from app-sre:

```
  bonfire deploy ccx-data-pipeline \
    --source=appsre \
    --ref-env insights-production \
    --local-config-path deploy/test1.yaml \
    --local-config-method merge \
    --namespace ${ns} \
    --optional-deps-method hybrid \
    --frontends false \
    --component archive-sync \
    --component rules-uploader \
    --component rules-processing \
    --component parquet-factory
```

And there needs to be somethign like this inside the deploy file even for services pulled

```
   - name: rules-processing
     host: gitlab
     repo: ccx/ccx-data-pipeline
     path: deploy/rules-processing.yml


   - name: parquet-factory
     host: gitlab
     repo: ccx/parquet-factory
     path: deploy/clowdapp.yaml
```

### Running IDP excluding components
This did not work (did not exclude) when I deployed them like so, partially from app-sre

```
bonfire deploy ccx-data-pipeline \
--source=appsre \
--ref-env insights-production \
-n ${ns} \
-c deploy/test1.yaml \
--exclude-components multiplexor
```
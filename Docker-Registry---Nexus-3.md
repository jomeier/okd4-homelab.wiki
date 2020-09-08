# Mirror OKD images

## OKD releases
```
oc adm release mirror --from "registry.svc.ci.openshift.org/origin/release:4.6.0-0.okd-2020-08-29-043816" --to nexus.sepp.net:5000/repository/quay.io/openshift/okd-content --to-release-image nexus.sepp.net:5000/repository/quay.io/openshift/okd:4.6.0-0.okd-2020-08-29-043816 --insecure=true
```

## OKD nightlies
```
oc adm release mirror --from "registry.svc.ci.openshift.org/origin/release:4.6.0-0.okd-2020-08-29-043816" --to nexus.sepp.net:5000/repository/registry.svc.ci.openshift.org/origin/4.6-2020-08-29-043816 --to-release-image nexus.sepp.net:5000/repository/registry.svc.ci.openshift.org/origin/release:4.6.0-0.okd-2020-08-29-043816 --insecure=true
```
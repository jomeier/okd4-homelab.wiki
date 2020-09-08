# Mirror OKD images

```
oc adm release mirror --from "registry.svc.ci.openshift.org/origin/release:4.6.0-0.okd-2020-08-29-043816" --to nexus.sepp.net:5000/repository/quay.io/openshift/okd-content --to-release-image nexus.sepp.net:5000/repository/quay.io/openshift/okd:4.6.0-0.okd-2020-08-29-043816 --insecure=true
```

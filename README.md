# Just Configurations
#### kubectl edit configmap coredns -n kube-system
#### cd ../ssl/
#### kubectl create secret tls mnpspbd-tls-secret   --cert=cert.pem   --key=key.pem   -n argocd 
#### kubectl edit deploy argocd-server -n argocd
#### add only args portions 
<pre>
containers:
- name: argocd-server
  args:
    - --insecure
</pre>

#### kubectl get svc argocd-server -n argocd

####  kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 --decode; echo

`kubectl get pods -n ia`  → Get all pods with in a cluster

`kubectl get events -n ia` → get the events under namespace

`kubectl logs <pod-name> -n ia` → get the logs of a pod

`kubectl describe pod <pod-name> -n ia` → Gives a description like image, environment variables and events.

`kubectl describe secretProviderClass ia-aip-frontend-nodejs-ia -n ia` →  To see secrets loaded for this pod. This is obtained from above describe command, see under Volumes: -> VolumeAttributes: secretProviderClass=ia-aip-frontend-nodejs-ia

`kubectl get hr -n ia` → get the Helm release name of each service

`kubectl delete hr <helm-release-name> -n ia` → deletes the helm release



Kubernetes Cheat sheet for all commands:  

[Kubernetes-Cheat-Sheet_07182019.pdf](https://tools.hmcts.net/confluence/download/attachments/1544030352/Kubernetes-Cheat-Sheet_07182019.pdf?version=1&modificationDate=1641482956153&api=v2&__ncforminfo=ixrQkICGKov2QEmFxdSm23q4PVzYCLs5LLi5wWeZ_OJ-SNArmR9FQMc84o_RRn8s8j2GYR9od1RmpEnuG3dPHDA_de5YR70swClE110YoYoy-CqMJMzz7A==)
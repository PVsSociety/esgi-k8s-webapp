# esgi-k8s-webapp

Manifests Kubernetes de l'application du projet ESGI « Infrastructure Kubernetes avec Vagrant et Ansible ».

Ce dépôt est la **source de vérité** suivie par ArgoCD (GitOps) : toute modification poussée ici est appliquée automatiquement au cluster.

| Fichier | Ressource | Rôle |
|---|---|---|
| `app/00-namespace.yaml` | Namespace `projet` | Isoler les ressources du projet |
| `app/01-storageclass.yaml` | StorageClass `nfs-static` | Décrire la classe de stockage NFS |
| `app/02-persistentvolume.yaml` | PersistentVolume `webapp-pv` | Le dossier NFS `192.168.56.9:/nfsha/exports/webapp` |
| `app/03-persistentvolumeclaim.yaml` | PersistentVolumeClaim `webapp-data` | La demande de stockage de l'application |
| `app/04-configmap.yaml` | ConfigMap `webapp-nginx` | Configuration nginx |
| `app/05-deployment.yaml` | Deployment `webapp` | 2 Pods nginx qui partagent le volume NFS |
| `app/06-service.yaml` | Service `webapp` | Adresse stable devant les Pods |
| `app/07-ingress.yaml` | Ingress `webapp` | Publication HTTP sur `webapp.esgi.net` |

Flux applicatif : client → HAProxy (hap01:80) → Ingress nginx → Service → Pod

Flux du stockage : Pod → PVC → PV → serveur NFS

Démo GitOps : changer `replicas` dans `app/05-deployment.yaml`, `git push`, puis `kubectl -n projet get pods`.

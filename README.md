# gitops-config — état désiré de gitops-lab

Dépôt GitOps lu par Argo CD (application `ministry-portal-gitops`, namespace `gitops-lab`).
Pour déployer une version : modifier `ministry-portal/values-gitops-lab.yaml`
(`image.tag`, `env.releaseVersion`), committer et pousser sur `main`.
Le webhook GitHub prévient Argo CD, qui synchronise aussitôt.
Retour arrière : `git revert` du commit, puis push.

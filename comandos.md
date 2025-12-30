## Comandos principais

**Básicos:**
- Listar todos os recursos: `kubectl get all`
- Listar pods: `kubectl get pods`
- Listar pods (detalhado): `kubectl get pods -o wide`
- Aplicar um arquivo (create/update): `kubectl apply -f arquivo.yaml`
- Criar a partir de um arquivo: `kubectl create -f arquivo.yaml`
- Deletar por tipo/nome: `kubectl delete <tipo> <nome>`
- Deletar por arquivo: `kubectl delete -f arquivo.yaml`

**Pods:**
- Descrever pod: `kubectl describe pod <nome>`
- Logs de um pod (seguindo): `kubectl logs -f <pod> [-c container]`
- Executar comando em pod (shell): `kubectl exec -it <pod> -- /bin/sh`
- Debug efêmero em pod: `kubectl debug -it <pod> --image=busybox -- /bin/sh`
- Watch/auto-refresh pods: `kubectl get pods -w`

**Deployments / Rollouts:**
- Escalar deployment: `kubectl scale deployment/<nome> --replicas=3`
- Status do rollout: `kubectl rollout status deployment/<nome>`
- Reverter rollout: `kubectl rollout undo deployment/<nome>`
- Histórico de rollout: `kubectl rollout history deployment/<nome>`
- Atualizar imagem: `kubectl set image deployment/<nome> <container>=<image>:<tag>`

**Serviços e Networking:**
- Expor deployment como LoadBalancer: `kubectl expose deployment <nome> --type=LoadBalancer --port=80`
- Port-forward para teste local: `kubectl port-forward svc/<nome> 8080:80`

**Namespaces e Contexto:**
- Listar namespaces: `kubectl get ns`
- Comandos em namespace específico: `kubectl -n <namespace> get pods`
- Contextos e kubeconfig: `kubectl config get-contexts` / `kubectl config use-context <contexto>`
- Apagar namespace inteiro: `kubectl delete namespace <nome>`

**Logs, Métricas e Eventos:**
- Logs do pod: `kubectl logs <pod> [-c container]`
- Métricas (se Metrics Server instalado): `kubectl top pods` / `kubectl top nodes`
- Ver eventos ordenados: `kubectl get events --sort-by=.metadata.creationTimestamp`

**Labels e Annotations:**
- Adicionar/alterar label: `kubectl label <tipo> <nome> key=value`
- Adicionar/alterar annotation: `kubectl annotate <tipo> <nome> key=valor`

**Nós e Manutenção:**
- Drain (preparar nó para manutenção): `kubectl drain <node>`
- Uncordon (trazer nó de volta): `kubectl uncordon <node>`

**Jobs / CronJobs:**
- Listar cronjobs: `kubectl get cronjobs`
- Listar jobs: `kubectl get jobs`

**Recursos e Salvamento:**
- Ver esquema/ajuda de recurso: `kubectl explain <recurso>`
- Salvar recurso em YAML: `kubectl get <tipo> <nome> -o yaml > arquivo.yaml`
- Aplicar configuração com kustomize: `kubectl apply -k <diretório>`

**Recursos Avançados:**
- Trabalhar com CRDs: `kubectl get <crdPlural>`
- Reaplicar em caso de falha: combine `kubectl describe`, `kubectl logs` e `kubectl apply` conforme necessário

**Atalhos úteis:**
- Saídas úteis: `-o yaml|json`
- Namespace curto: `-n <namespace>`
- Kubeconfig alternativo: `--kubeconfig <arquivo>`

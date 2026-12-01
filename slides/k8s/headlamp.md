# Headlamp

- Kubernetes has a [web dashboard][k8s-dashboard], but it's deprecated

- It has been superseded by [Headlamp][headlamp]

- Headlamp can be used:

  - as a web app on a Kubernetes cluster ("in-cluster")

  - as a local desktop app

- Headlamp can be used to access multiple clusters

  (even when used in-cluster)

[k8s-dashboard]: https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/
[headlamp]: https://headlamp.dev/

---

## In-cluster deployment

- Step 1: run Headlamp on our cluster

  (by installing a Helm chart or applying some YAML)

- Step 2: obtain a *token*

  (conceptually similar to a login+password)

- Step 3: connect to Headlamp

---

## If you're attending Jérôme's class...

- Headlamp has probably been deployed automatically on your cluster

- Connect to `http://<firstnode>:32100`

- If you see a Headlamp login page, good news: Headlamp is installed!

- To authenticate, put your password in the `ID token` field

*If Headlamp isn't installed, check the next slides to learn how to set it up!*

---

## Installing Headlamp in-cluster

- The recommended method is to use the Helm chart

  (it makes it easier to customize and adjust settings)

.lab[

- Add the Headlamp Helm repo:
  ```bash
  helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
  ```

- Install the Helm chart:
  ```bash
  helm install headlamp headlamp/headlamp --namespace kube-system
  ```

]

- If you prefer to use plain YAML, check the [installation documentation][headlamp-install-doc].

[headlamp-install-doc]: https://headlamp.dev/docs/latest/installation/in-cluster/#using-simple-yaml

---

## Obtaining a token

- Standard Kubernetes authentication token

  (JWT - JSON Web Token; also used by ServiceAccounts)

- By default, Headlamp creates a `headlamp` ServiceAccount

- That ServiceAccount has `cluster-admin` privileges

  (= all permissions on the entire cluster)

.lab[

- Create a token for that ServiceAccount:
  ```bash
  kubectl create token headlamp --namespace kube-system --duration=4h
  ```

]

.warning[This token gives `cluster-admin` privileges! It's like being `root` on the whole cluster.]

---

## Connecting to in-cluster headlamp

- By default, Headlamp isn't exposed to the outside world

  (it uses a `ClusterIP` service)

- For temporary access, or for local clusters:

  *use `kubectl port-forward` to access Headlamp's service*

- For permanent access on production clusters:

  *expose Headlamp with an Ingress or HTTPRoute*

- For testing and training environments (e.g. kubeadm lab clusters):

  *expose Headlamp with a NodePort*

---

## Exposing Headlamp

- If we run `kubectl` on our local machine:

  `kubectl port-forward service/headlamp -n kube-system 1234:80`

  *...then connect to http://localhost:1234*

- If we run `kubectl` on a remote cluster:

  `kubectl patch service/headlamp -n kube-system --patch '{"spec": {"type": "NodePort"}}'`

  `kubectl get service/headlamp -n kube-system`

  *...then connect to the allocated `NodePort`.*

- Use the token generated earlier to authenticate

---

## Desktop app

- Headlamp will use our `kubeconfig` file

  (exactly like `kubectl` does)

- Headlamp will use our Kubernetes permissions

  (we will have exactly the same permissions as we had with `kubectl`)

- To try Headlamp:

  - [download it][download-headlamp] for your platform

  - run it

  - if you already have a kubeconfig file, your cluster(s) will be visible

  - if your cluster is in another kubeconfig, check the next slide!

[download-headlamp]: https://headlamp.dev/#download-platforms

---

## Adding a cluster from another kubeconfig file

- This method is useful if your cluster is in a separate kubeconfig file

  (for instance: when working with training lab environments!)

- First, save the kubeconfig file on your machine

  (where Headlamp is running)

- Then, in Headlamp, click on "Add Cluster" (lower left corner)

- Then "Load from KubeConfig"

- Select the kubeconfig file

- Make sure that the cluster shows up and click "Next", then "Finish"

- The cluster should now show up in the list of clusters!

---

## Special case - private addresses

- This applies only to some instructor-led classes

  (your instructor will tell you if you need to do this!)

- You might get a connection error when trying to connect to the cluster

  (this is because the kubeconfig file uses a private, internal address)

- If that happens, open the kubeconfig file and check the `server:` URL

- Replace the private address (e.g. `10.10.X.Y`) with the public address

  (use the public address of `node1`; that's the one you use for SSH access)

- Make sure that you leave the port intact (e.g. `:6443`)

---

## Connecting to the cluster

- In the list of clusters, click on the name of the cluster

- The "Overview" panel should load up, showing CPU, Memory, Pods, Nodes

- You're all set!

---

## Things to do with Headlamp

- Click on `Nodes` to view cluster composition and load

- Click on `Workloads` to see Pods, Deployments, DaemonSets, etc.

- Click on `Network` to see Services, Ingresses, HTTPRoutes, etc.

- Click on `Create` (lower left corner), then:

  - copy-paste YAML

  - or go to the `Form` tab fod guided resource creation

  - then click back on `Editor` to see a template for the selected resource

???

:EN:- The Headlamp dashboard
:FR:- Le tableau de bord Headlamp

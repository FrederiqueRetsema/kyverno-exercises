# Exercise 1: Installation

## Installation and policy to change new namespaces:

* Use Minikube to start a new cluster: 
  ```bash
  minikube start \
        --profile kyverno-exercises \
        --cpus 2 \
        --memory 4096 \
        --cni cilium
     ```

* Install Kyverno 1.18.0 (or any other version that support both the old and
  the new formatting standards) on this cluster

* Add the Pod Security Standards Kyverno templates to your cluster

* When a new namespace is created, I'd like to automatically add
  `ResourceQuota` and `LimitRange` resources to this namespace. (For this
  excercise, it doesn't matter too much which values you use for the content
  of these resources)

* Forbid to create objects in the default namespace

* Create test sets for all Kyverno resources

## Solution

* __Start minikube__:

  ```bash
  minikube start \
        --profile kyverno-exercises \
        --cpus 2 \
        --memory 4096 \
        --cni cilium
  ```

* __Install Kyverno 1.18.0 (or any other version that support both the old and__
  __the new formatting standards) on this cluster__

  ```bash
  kubectl create namespace kyverno
  helm install kyverno kyverno/kyverno -n kyverno
  ```

  In my case this installed version 1.18.2, which worked.

  When you need to specify a version, use version 3.8.0 for Kyverno 1.18.0:

  ```
  helm install kyverno kyverno/kyverno -n kyverno --version 3.8.0
  ```

  You can find the correct version number by searching for Kyverno on
  [artifact hub](https://artifacthub.io/). Click on the menu, under "Chart
  versions", on the link "See all". You will see a list with chart versions
  and kyverno versions. 

  ![helm versions](./helm-versions.png)


* __Add the Pod Security Standards Kyverno templates to your cluster__

   ```bash
   helm install kyverno-policies kyverno/kyverno-policies -n kyverno
   ```

* __When a new namespace is created, I'd like to automatically add__
  __`ResourceQuota` and `LimitRange` resources to this namespace. (For this__
  __excercise, it doesn't matter too much which values you use for the content__
  __of these resources)__

  * You should use a generate policy
  * Use variables as values from the original request
  * See for the result the file `kyverno_new_namespace.yaml`
  * Deploy with:
    ```bash
    kubectl apply -f kyverno_new_namespace.yaml
    ```

    Test with:
    ```bash
    kubectl create ns new-namespace
    kubectl get limitrange -n new-namespace
    kubectl get resourcequota -n new-namespace
    ```

* __Forbid to create objects in the default namespace__

  * This is a validation rule: you should block something
  * See `kyverno_no_objects_in_default_namespace.yaml`
  * Deploy with:

  ```bash
  kubectl apply -f kyverno_new_namespace.yaml
  ```

  * Tests:

  The following commands will fail until you add a namespace
  (for example: `-n new-namespace`)

  ```bash
  kubectl run --image nginx my-pod 
  kubectl create service clusterip my-service --tcp=80
  kubectl create deployment --image nginx my-deployment
  ```
* __Create test sets for all Kyverno resources__

  See: '/tests' directory

# Exercise 2: cost allocation

## Tasks

* Create a validation policy that checks if the `comp.department` annotation
  has valid values: it should be one of `ict`, `sales`, `logistics` or
  `marketing`
* Create a validation policy that checks if the `comp.cost-center` annotation
  has valid values: it should be one of `CC0001`, `CC5020`, `CC7102` or
  `CC9000`
* Create a mutation policy: when cost center or department are not present,
  use the cost center and/or department of the namespace

## Solution

* __Create a validation policy that checks if the `comp.department`__
  __annotation has valid values: it should be one of `ict`, `sales`,__
  __`logistics` or `marketing`__
* __Create a validation policy that checks if the `comp.costcenter` annotation__
  __has valid values: it should be one of `CC0001`, `CC5020`, `CC7102` or__
  __`CC9000`__

  See: `kyverno-comp.department-should-be-correct.yaml`
  See: `kyverno-comp.cost-center-should-be-correct.yaml`

  You can try it by creating a pod with
  (in)correct labels: 

  ```
  apiVersion: v1
  kind: Pod
  metadata:
    name: nginx
    namespace: new-ns-1
    annotations:
      comp.costcenter: "CC9000" # or for example CC9000 for valid
      comp.department: "ict" # or for example   ict for valid
  spec:
    containers:
    - name: nginx
      image: nginx:1.14.2
      ports:
      - containerPort: 80
  ```

* __Create a mutation policy: when cost center or department are not present,__
  __use the cost center and/or department of the namespace__

  See: 'kyverno-mutate-cost-annotations.yaml`
  See: 'kyverno-comp.department-should-be-correct.yaml'

  You can test this, by deploying a namespace with correct labels
  and pods with or without these labels:

  ```
  apiVersion: v1
  kind: namespace
  metadata:
    name: new-ns-2
    annotations:
      comp.costcenter: "CC9000"
      comp.department: "ict"      
  ---
  apiVersion: v1
  kind: Pod
  metadata:
    name: nginx
    namespace: new-ns-2
  spec:
    containers:
    - name: nginx
      image: nginx:1.14.2
      ports:
      - containerPort: 80
  ```

  What you see in the cel based tests is that the namespaceObject data
  couldn't be used in the tests (yet?).
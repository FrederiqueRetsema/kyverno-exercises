# Exercise 4 - webhooks

* Check all images that are used in your cluster with Trivy regularly
  (Assume that all resources are deployed using deployments)
* Check if all images are verified, show one example that is and one example
  that isn't verified
* Show the Kyverno UI to see which resources are valid and which resources
  are not.

## Trivy

* __Check all images that are used in your cluster with Trivy regularly__
  __(Assume that all resources are deployed using deployments)__

  The most important part here are not the Kyverno policies, it's the idea
  that you cannot call Trivy from a mutation policy via the background
  process.

  To get this done, you need the combination of the Trivy operator and
  Kyverno mutation policies that respond to VulnerabilityReports from
  Trivy. You can automatically respond to new resources by adding
  `scanJobsOnNewWorkload: true` to the helm settings.

  From the Kyverno-part we need one change in permissions:

  `kyverno-background-controller-rbac.yaml`: more permissions are needed to
  update the ReplicaSet

  There are two policies:

  * `kyverno-label-vulnerable-pods.yaml`: adds labels to ReplicaSets with the
    number of critical vulnerabilities (mutation policy)

  * `kyverno-check-vulnerabilities.yaml`: uses that value for a validate
    policy. Please mind that the way of working with the Trivy operator
    needs time, this means that enforcing the policy doesn't make sense.
    You can use the PolicyReport to get replicasets that are not complient.
    Or use the original bash command to get all replicasets with
    vulnerabilities:

    `kubectl get rs -A -o json | jq '.items[] | select(.metadata.annotations."security.scan/critical-count" != "0") | .metadata.name'`
 
   * When you start a new deployment, it can take a few minutes before
     the labels are added.

* __Show the Kyverno UI to see which resources are valid and which resources__
  __are not.__

  Install the Kyverno UI with:
  ```bash
  helm upgrade --install policy-reporter policy-reporter/policy-reporter --create-namespace -n policy-reporter --set ui.enabled=true
  kubectl port-forward service/policy-reporter-ui 8081:8080 -n policy-reporter
  ```

  When you installed the UI and used portforwarding as mentioned, you can go to
  `localhost:8081` in the browser.
  
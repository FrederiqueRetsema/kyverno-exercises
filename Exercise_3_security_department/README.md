# Exercise 3 - deny Nginx 1.31

* You have a certain bug that just accurs with nginx version 1.31. You'd like
  to get a list of pods or deployments that currently use that version of
  nginx. (The latest version of nginx is newer than version 1.31).

* An employee that didn't function too well thought: "let me please my
  colleages". He added randomly annotations you_will_be_fired_too: "true"
  to different types of resources. You want a list of resources that have
  this annotations.

* Create test sets for all Kyverno resources

## Solution

* __You have a certain bug that just accurs with nginx version 1.31. You'd like__
  __to get a list of pods or deployments that currently use that version of__
  __nginx. (The latest version of nginx is newer than version 1.31).__

  There are multiple solutions. My AI tool came up with 
  `kyverno-deny-nginx-1.31.yaml`, which works fine. I thought that it would use
  something like 

  ```yaml
  containers:
  - =(image): "!nginx:1.31*"
  ```

  ...but it didn't. So I asked to add a second policy, with the same test set, 
  for this solution.

* __An employee that didn't function too well thought: "let me please my__
  __colleages". He added randomly annotations you_will_be_fired_too: "true"__
  __to different types of resources. You want a list of resources that have__
  __this annotations.__

  I liked the idea of having "*" as kind of resource, but the kyverno CLI didn't
  accept that:

  ![kyverno-invalid-policy](./invalid-policy.png)

  The live environment did accept the star, but just for `background: false`.
  Which of course wasn't what I intended with the case. So I had to revert the
  star and add the list of resources. Unfortunately...
  
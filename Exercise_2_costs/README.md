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

  See: `comp.department-should-be-correct.yaml`

* __Create a validation policy that checks if the `comp.costcenter` annotation__
  __has valid values: it should be one of `CC0001`, `CC5020`, `CC7102` or__
  __`CC9000`__

  See: `comp.cost-center-should-be-correct.yaml`

* __Create a mutation policy: when cost center or department are not present,__
  __use the cost center and/or department of the namespace__


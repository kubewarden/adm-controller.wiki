# Kubewarden upgrade statement
> This document has been wrote considering the single version proposal: https://github.com/kubewarden/rfc/pull/4/files

> THIS IS A DRAFT. FEEL FREE TO CHANGE THIS AS MUCH AS YOU WOULD LIKE.

This document describes how Kubewarden versioning works and how users can upgrade their stack. The Kubewarden project uses [Semantic versioning](https://semver.org/) to define the version of all its components. In other words, the version follows the `MAJOR.MINOR.PATCH` pattern.  The supported versions are the two latest releases.  This means that if the latest version released of the Kubewarden components is `1.2.0`. Both `1.2.0` and `1.1.0` version are under active maintenance. 

> QUESTION: Do we really want to keep the two latest releases under active maintenance? I think just keeping the latest version is enough

The Kubewarden components that follow the rules described here are:

- `kubewarden-controller`
- `policy-server`
- `kwctl`
- Policies
- SDKs

`kubewarden-controller`, `policy-server` and `kwctl` share the same `MAJOR`  and `MINOR` version. But the `PATCH` version can increase independently. 

## Version compatibility among components

`kubewarden-controller`, `policy-server` and `kwctl` should run the same `MAJOR`/`MINOR` . Therefore, if the `kubewarden-controller` version running is `1.1.x`, the `policy-server` and `kwctl` version in use should be `1.1.x`  as well.

Considering that `kwctl` and `policy-server` should run policies from older versions. Policies and the SDKs used to write them are independent from the other components. Their version does not need to be synchronized with the remain of the components. 


## Upgrade paths

When upgrading a components, it is allowed to upgrade multiple `PATCH` version in a single shoot. However, the upgrade of multiple `MAJOR` or `MINOR` versions in a single upgrade is not supported. For example, the user is allowed to upgrade components from version `1.1.10` to `1.1.50` in a single upgrade. But the upgrade from `1.1.10` to `1.5.0` is not supported. In these cases, the user must upgrade individually to each `MAJOR`/`MINOR` version between the two versions. Therefore, it's necessary to upgrade `1.1.10` to `1.2.0` then `1.3.0` then `1.4.0` and finally to `1.5.0`.

> QUESTION: When upgrading major version, is it necessary upgrade minor version individually as well?

## Upgrade order

Kuberwarden users should upgrade the stack starting in the `kubewarden-controller`. After that, the `policy-server` and `kwctl` can be upgraded.

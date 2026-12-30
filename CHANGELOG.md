cookbook-barnyard2 CHANGELOG
===============

## 1.1.0

  - Miguel Negrón
    - [77a2360] Merge pull request #35 from redBorder/improvement/#28039_objects_databag_errors
  - manegron
    - [f8f2d9e] Load only the object items of rBglobal that exist

## 1.0.5

  - Miguel Negrón
    - [a5a3467] Merge pull request #34 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [71febf9] Add the cookbook dependencies and the installed packages to the SBOM

## 1.0.4

  - Miguel Negrón
    - [baa4ec1] Merge pull request #32 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [df99be1] Update the pinned actions to their Node 24 versions

## 1.0.3

  - Miguel Negrón
    - [0f3f76a] Merge pull request #28 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [d0762e1] Pin the CI tools and restrict the workflow token

## 1.0.2

  - Miguel Negrón
    - [a3d45cf] Merge pull request #27 from redBorder/bugfix/rpm_release
  - manegron
    - [a3d45cf] Use the same RPM release as the other cookbooks

## 1.0.1

  - Miguel Negrón
    - [92df7f8] Merge pull request #26 from redBorder/feature/sbom
  - manegron
    - [92df7f8] Generate the SBOM and the vulnerability report of each release

## 1.0.0

  - manegron
    - [07dd51a] Fix File.exists? by File.exist?

## 0.2.0

  - Miguel Negrón
    - [0a429d9] Merge pull request #24 from redBorder/improvement/#26867_reduce_chef_server_queries
  - manegron
    - [0a429d9] Merge pull request #24 from redBorder/improvement/#26867_reduce_chef_server_queries
    - [6c0b4f9] Reduce chef server queries

## 0.1.8

  - manegron
    - [9153963] Upload cookbook only if opscode-erchef is active

## 0.1.7

  - David
    - [79c8e55] Merge pull request #22 from redBorder/bugfix/#24045_barnyard_fails_in_case_the_sensor_name_contains_a_space
  - Rafael Gomez
    - [3e09021] Sanitize sensor name

## 0.1.6

  - manegron
    - [e4407fc] Change rescue behaviour

## 0.1.5

  - manegron
    - [ecf014d] Fix load permissions

## 0.1.4

  - jnavarrorb
    - [0eff54f] Remove executable permissions on non-executable files

## 0.1.3

  - nilsver
    - [53ab6d5] remove flush cache

## 0.1.2

  - nilsver
    - [f81ee71] change http2k service to http2k cdomain

## 0.1.1

  - Miguel Negrón
    - [c655453] Add pre and postun to clean the cookbook

## 0.1.0

  - Miguel Alvarez
    - [cae53ad] Fix sensor name enrichment for ips ssh

## 0.0.7

  - Miguel Negrón
    - [2168330] Change cookbook owner
  - David Vanhoucke
    - [fa72c83] set correct http mode

This file is used to list changes made in each version of the example cookbook.

0.0.6
-----
- [David Vanhoucke <dvanhoucke@redborder.com]
  - Changed http to deflated mode

0.0.1
-----
- [Alberto Rodríguez <arodriguez@redborder.com]
  - COMMIT_REF Initial release of cookbook example

- - -
Check the [Markdown Syntax Guide](http://daringfireball.net/projects/markdown/syntax) for help with Markdown.

The [Github Flavored Markdown page](http://github.github.com/github-flavored-markdown/) describes the differences between markdown on github and standard markdown.

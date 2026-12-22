--- 
title: path_route_sets
hide_title: false
hide_table_of_contents: false
keywords:
  - path_route_sets
  - load_balancer
  - oci
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the path_route_sets resource in the oci load_balancer service using SQL"
custom_edit_url: null
image: /img/stackql-oci-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>path_route_sets</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="path_route_sets" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="oci.load_balancer.path_route_sets" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

The path route set information is being retrieved.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The unique name for this set of path route rules. Avoid entering confidential information.  Example: `example_path_route_set` </td>
</tr>
<tr>
    <td><CopyableCode code="pathRoutes" /></td>
    <td><code>array</code></td>
    <td>The set of path route rules.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A named set of path route rules. For more information, see&lt;br /&gt;&#91;Managing Request Routing&#93;(/Content/Balance/Tasks/managingrequest.htm).&lt;br /&gt;&lt;br /&gt;**Warning:** Oracle recommends that you avoid using any confidential information when you supply string values using the API.&lt;br /&gt;

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The unique name for this set of path route rules. Avoid entering confidential information.  Example: `example_path_route_set` </td>
</tr>
<tr>
    <td><CopyableCode code="pathRoutes" /></td>
    <td><code>array</code></td>
    <td>The set of path route rules.</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-loadBalancerId"><code>loadBalancerId</code></a>, <a href="#parameter-pathRouteSetName"><code>pathRouteSetName</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Gets the specified path route set's configuration information.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-loadBalancerId"><code>loadBalancerId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Lists all path route sets associated with the specified load balancer.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-loadBalancerId"><code>loadBalancerId</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-pathRoutes"><code>pathRoutes</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a></td>
    <td>Adds a path route set to a load balancer. For more information, see&lt;br /&gt;&#91;Managing Request Routing&#93;(/Content/Balance/Tasks/managingrequest.htm).&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-loadBalancerId"><code>loadBalancerId</code></a>, <a href="#parameter-pathRouteSetName"><code>pathRouteSetName</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-pathRoutes"><code>pathRoutes</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a></td>
    <td>Overwrites an existing path route set on the specified load balancer. Use this operation to add, delete, or alter&lt;br /&gt;path route rules in a path route set.&lt;br /&gt;&lt;br /&gt;To add a new path route rule to a path route set, the `pathRoutes` in the&lt;br /&gt;&#91;UpdatePathRouteSetDetails&#93;(#/en/loadbalancer/20170115/requests/UpdatePathRouteSetDetails) object must include&lt;br /&gt;both the new path route rule to add and the existing path route rules to retain.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-loadBalancerId"><code>loadBalancerId</code></a>, <a href="#parameter-pathRouteSetName"><code>pathRouteSetName</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Deletes a path route set from the specified load balancer.&lt;br /&gt;&lt;br /&gt;To delete a path route rule from a path route set, use the&lt;br /&gt;&#91;UpdatePathRouteSet&#93;(#/en/loadbalancer/20170115/PathRouteSet/UpdatePathRouteSet) operation.&lt;br /&gt;</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-loadBalancerId">
    <td><CopyableCode code="loadBalancerId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/Content/General/Concepts/identifiers.htm) of the load balancer associated with the path route set to delete.</td>
</tr>
<tr id="parameter-pathRouteSetName">
    <td><CopyableCode code="pathRouteSetName" /></td>
    <td><code>string</code></td>
    <td>The name of the path route set to delete.  Example: `example_path_route_set` </td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>OCI region identifier (e.g. us-ashburn-1, ap-sydney-1); resolves from OCI_REGION when not supplied in the query. (default: us-ashburn-1, x-stackQL-envVar: OCI_REGION)</td>
</tr>
<tr id="parameter-opc-request-id">
    <td><CopyableCode code="opc-request-id" /></td>
    <td><code>string</code></td>
    <td>The unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. </td>
</tr>
<tr id="parameter-opc-retry-token">
    <td><CopyableCode code="opc-retry-token" /></td>
    <td><code>string</code></td>
    <td>A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). </td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Gets the specified path route set's configuration information.

```sql
SELECT
name,
pathRoutes
FROM oci.load_balancer.path_route_sets
WHERE loadBalancerId = '{{ loadBalancerId }}' -- required
AND pathRouteSetName = '{{ pathRouteSetName }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="list">

Lists all path route sets associated with the specified load balancer.

```sql
SELECT
name,
pathRoutes
FROM oci.load_balancer.path_route_sets
WHERE loadBalancerId = '{{ loadBalancerId }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Adds a path route set to a load balancer. For more information, see&lt;br /&gt;&#91;Managing Request Routing&#93;(/Content/Balance/Tasks/managingrequest.htm).&lt;br /&gt;

```sql
INSERT INTO oci.load_balancer.path_route_sets (
name,
pathRoutes,
loadBalancerId,
region,
opc-request-id,
opc-retry-token
)
SELECT 
'{{ name }}' /* required */,
'{{ pathRoutes }}' /* required */,
'{{ loadBalancerId }}',
'{{ region }}',
'{{ opc-request-id }}',
'{{ opc-retry-token }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: path_route_sets
  props:
    - name: loadBalancerId
      value: "{{ loadBalancerId }}"
      description: Required parameter for the path_route_sets resource.
    - name: region
      value: "{{ region }}"
      description: Required parameter for the path_route_sets resource.
    - name: name
      value: "{{ name }}"
      description: |
        The name for this set of path route rules. It must be unique and it cannot be changed. Avoid entering
        confidential information.
        Example: \`example_path_route_set\`
    - name: pathRoutes
      description: |
        The set of path route rules.
      value:
        - backendSetName: "{{ backendSetName }}"
          path: "{{ path }}"
          pathMatchType:
            matchType: "{{ matchType }}"
    - name: opc-request-id
      value: "{{ opc-request-id }}"
      description: The unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
      description: The unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
    - name: opc-retry-token
      value: "{{ opc-retry-token }}"
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="replace"
    values={[
        { label: 'replace', value: 'replace' }
    ]}
>
<TabItem value="replace">

Overwrites an existing path route set on the specified load balancer. Use this operation to add, delete, or alter&lt;br /&gt;path route rules in a path route set.&lt;br /&gt;&lt;br /&gt;To add a new path route rule to a path route set, the `pathRoutes` in the&lt;br /&gt;&#91;UpdatePathRouteSetDetails&#93;(#/en/loadbalancer/20170115/requests/UpdatePathRouteSetDetails) object must include&lt;br /&gt;both the new path route rule to add and the existing path route rules to retain.&lt;br /&gt;

```sql
REPLACE oci.load_balancer.path_route_sets
SET 
pathRoutes = '{{ pathRoutes }}'
WHERE 
loadBalancerId = '{{ loadBalancerId }}' --required
AND pathRouteSetName = '{{ pathRouteSetName }}' --required
AND region = '{{ region }}' --required
AND pathRoutes = '{{ pathRoutes }}' --required
AND opc-request-id = '{{ opc-request-id}}'
AND opc-retry-token = '{{ opc-retry-token}}';
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

Deletes a path route set from the specified load balancer.&lt;br /&gt;&lt;br /&gt;To delete a path route rule from a path route set, use the&lt;br /&gt;&#91;UpdatePathRouteSet&#93;(#/en/loadbalancer/20170115/PathRouteSet/UpdatePathRouteSet) operation.&lt;br /&gt;

```sql
DELETE FROM oci.load_balancer.path_route_sets
WHERE loadBalancerId = '{{ loadBalancerId }}' --required
AND pathRouteSetName = '{{ pathRouteSetName }}' --required
AND region = '{{ region }}' --required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>

--- 
title: logs
hide_title: false
hide_table_of_contents: false
keywords:
  - logs
  - logging
  - oci
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the logs resource in the oci logging service using SQL"
custom_edit_url: null
image: /img/stackql-oci-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>logs</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="logs" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="oci.logging.logs" /></td></tr>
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

The log object was retrieved.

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The OCID of the resource.</td>
</tr>
<tr>
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The OCID of the compartment that the resource belongs to.</td>
</tr>
<tr>
    <td><CopyableCode code="configuration" /></td>
    <td><code>object</code></td>
    <td>Log object configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="definedTags" /></td>
    <td><code>object</code></td>
    <td>Defined tags for this resource. Each key is predefined and scoped to a namespace. For more information, see &#91;Resource Tags&#93;(/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Operations": &#123;"CostCenter": "42"&#125;&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>The user-friendly display name. This must be unique within the enclosing resource, and it's changeable. Avoid entering confidential information. </td>
</tr>
<tr>
    <td><CopyableCode code="freeformTags" /></td>
    <td><code>object</code></td>
    <td>Free-form tags for this resource. Each tag is a simple key-value pair with no predefined name, type, or namespace. For more information, see &#91;Resource Tags&#93;(/Content/General/Concepts/resourcetags.htm). Example: `&#123;"Department": "Finance"&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="isEnabled" /></td>
    <td><code>boolean</code></td>
    <td>Whether or not this resource is currently enabled.</td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>The pipeline state. (CREATING, ACTIVE, UPDATING, INACTIVE, DELETING, FAILED) (x-obmcs-top-level-enum: #/definitions/LogLifecycleState)</td>
</tr>
<tr>
    <td><CopyableCode code="logGroupId" /></td>
    <td><code>string</code></td>
    <td>Log group OCID.</td>
</tr>
<tr>
    <td><CopyableCode code="logType" /></td>
    <td><code>string</code></td>
    <td>The logType that the log object is for, whether custom or service. (CUSTOM, SERVICE) (default: CUSTOM)</td>
</tr>
<tr>
    <td><CopyableCode code="retentionDuration" /></td>
    <td><code>integer (int32)</code></td>
    <td>Log retention duration in 30-day increments (30, 60, 90 and so on until 180).</td>
</tr>
<tr>
    <td><CopyableCode code="tenancyId" /></td>
    <td><code>string</code></td>
    <td>The OCID of the tenancy.</td>
</tr>
<tr>
    <td><CopyableCode code="timeCreated" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the resource was created.</td>
</tr>
<tr>
    <td><CopyableCode code="timeLastModified" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the resource was last modified.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Log object configuration summary.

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The OCID of the resource.</td>
</tr>
<tr>
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The OCID of the compartment that the resource belongs to.</td>
</tr>
<tr>
    <td><CopyableCode code="configuration" /></td>
    <td><code>object</code></td>
    <td>Log object configuration.</td>
</tr>
<tr>
    <td><CopyableCode code="definedTags" /></td>
    <td><code>object</code></td>
    <td>Defined tags for this resource. Each key is predefined and scoped to a namespace. For more information, see &#91;Resource Tags&#93;(/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Operations": &#123;"CostCenter": "42"&#125;&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>The user-friendly display name. This must be unique within the enclosing resource, and it's changeable. Avoid entering confidential information. </td>
</tr>
<tr>
    <td><CopyableCode code="freeformTags" /></td>
    <td><code>object</code></td>
    <td>Free-form tags for this resource. Each tag is a simple key-value pair with no predefined name, type, or namespace. For more information, see &#91;Resource Tags&#93;(/Content/General/Concepts/resourcetags.htm). Example: `&#123;"Department": "Finance"&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="isEnabled" /></td>
    <td><code>boolean</code></td>
    <td>Whether or not this resource is currently enabled.</td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>The pipeline state. (CREATING, ACTIVE, UPDATING, INACTIVE, DELETING, FAILED) (x-obmcs-top-level-enum: #/definitions/LogLifecycleState)</td>
</tr>
<tr>
    <td><CopyableCode code="logGroupId" /></td>
    <td><code>string</code></td>
    <td>Log group OCID.</td>
</tr>
<tr>
    <td><CopyableCode code="logType" /></td>
    <td><code>string</code></td>
    <td>The logType that the log object is for, whether custom or service. (CUSTOM, SERVICE) (default: CUSTOM)</td>
</tr>
<tr>
    <td><CopyableCode code="retentionDuration" /></td>
    <td><code>integer (int32)</code></td>
    <td>Log retention duration in 30-day increments (30, 60, 90 and so on until 180).</td>
</tr>
<tr>
    <td><CopyableCode code="timeCreated" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the resource was created.</td>
</tr>
<tr>
    <td><CopyableCode code="timeLastModified" /></td>
    <td><code>string (date-time)</code></td>
    <td>Time the resource was last modified.</td>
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
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-logId"><code>logId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Gets the log object configuration for the log object OCID.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-logType"><code>logType</code></a>, <a href="#parameter-sourceService"><code>sourceService</code></a>, <a href="#parameter-sourceResource"><code>sourceResource</code></a>, <a href="#parameter-displayName"><code>displayName</code></a>, <a href="#parameter-lifecycleState"><code>lifecycleState</code></a>, <a href="#parameter-page"><code>page</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-sortBy"><code>sortBy</code></a>, <a href="#parameter-sortOrder"><code>sortOrder</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Lists the specified log group's log objects.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-displayName"><code>displayName</code></a>, <a href="#parameter-logType"><code>logType</code></a></td>
    <td><a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Creates a log within the specified log group. This call fails if a log group has already been created&lt;br /&gt;with the same displayName or (service, resource, category) triplet.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-logId"><code>logId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-if-match"><code>if-match</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Updates the existing log object with the associated configuration. This call&lt;br /&gt;      fails if the log object does not exist.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-logId"><code>logId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-if-match"><code>if-match</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Deletes the log object in a log group.</td>
</tr>
<tr>
    <td><a href="#change_log_log_group"><CopyableCode code="change_log_log_group" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-logGroupId"><code>logGroupId</code></a>, <a href="#parameter-logId"><code>logId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-if-match"><code>if-match</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Moves a log into a different log group within the same tenancy.  When provided, the If-Match is checked against the ETag values of the resource.&lt;br /&gt;</td>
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
<tr id="parameter-logGroupId">
    <td><CopyableCode code="logGroupId" /></td>
    <td><code>string</code></td>
    <td>OCID of a log group to work with.</td>
</tr>
<tr id="parameter-logId">
    <td><CopyableCode code="logId" /></td>
    <td><code>string</code></td>
    <td>OCID of a log to work with.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>OCI region identifier (e.g. us-ashburn-1, ap-sydney-1); resolves from OCI_REGION when not supplied in the query. (default: us-ashburn-1, x-stackQL-envVar: OCI_REGION)</td>
</tr>
<tr id="parameter-displayName">
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>Resource name.</td>
</tr>
<tr id="parameter-if-match">
    <td><CopyableCode code="if-match" /></td>
    <td><code>string</code></td>
    <td>For optimistic concurrency control. In the PUT or DELETE call for a resource, set the `if-match` parameter to the value of the etag from a previous GET or POST response for that resource. The resource will be updated or deleted only if the etag you provide matches the resource's current etag value. </td>
</tr>
<tr id="parameter-lifecycleState">
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>Lifecycle state of the log object</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>When setting the page limit, specifies the maximum number of unfiltered records that can be fetched from the data store in one request. Filtering happens after the records are retrieved. Subsequent pages might include results that match the query criteria. </td>
</tr>
<tr id="parameter-logType">
    <td><CopyableCode code="logType" /></td>
    <td><code>string</code></td>
    <td>The logType that the log object is for, whether custom or service.</td>
</tr>
<tr id="parameter-opc-request-id">
    <td><CopyableCode code="opc-request-id" /></td>
    <td><code>string</code></td>
    <td>Unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. </td>
</tr>
<tr id="parameter-opc-retry-token">
    <td><CopyableCode code="opc-retry-token" /></td>
    <td><code>string</code></td>
    <td>A token that uniquely identifies a request so it can be retried in case of a timeout or server error, without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). </td>
</tr>
<tr id="parameter-page">
    <td><CopyableCode code="page" /></td>
    <td><code>string</code></td>
    <td>For list pagination. The value of the `opc-next-page` or `opc-previous-page` response header from the previous "List" call. For important details about how pagination works, see &#91;List Pagination&#93;(/iaas/Content/API/Concepts/usingapi.htm#nine). </td>
</tr>
<tr id="parameter-sortBy">
    <td><CopyableCode code="sortBy" /></td>
    <td><code>string</code></td>
    <td>The field to sort by (one column only). Default sort order is ascending exception of `timeCreated` and `timeLastModified` columns (descending). </td>
</tr>
<tr id="parameter-sortOrder">
    <td><CopyableCode code="sortOrder" /></td>
    <td><code>string</code></td>
    <td>The sort order to use, whether 'asc' or 'desc'. </td>
</tr>
<tr id="parameter-sourceResource">
    <td><CopyableCode code="sourceResource" /></td>
    <td><code>string</code></td>
    <td>Log object resource, which is a field of LogSummary.Configuration.Source.</td>
</tr>
<tr id="parameter-sourceService">
    <td><CopyableCode code="sourceService" /></td>
    <td><code>string</code></td>
    <td>Service that created the log object, which is a field of LogSummary.Configuration.Source.</td>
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

Gets the log object configuration for the log object OCID.&lt;br /&gt;

```sql
SELECT
id,
compartmentId,
configuration,
definedTags,
displayName,
freeformTags,
isEnabled,
lifecycleState,
logGroupId,
logType,
retentionDuration,
tenancyId,
timeCreated,
timeLastModified
FROM oci.logging.logs
WHERE logGroupId = '{{ logGroupId }}' -- required
AND logId = '{{ logId }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="list">

Lists the specified log group's log objects.

```sql
SELECT
id,
compartmentId,
configuration,
definedTags,
displayName,
freeformTags,
isEnabled,
lifecycleState,
logGroupId,
logType,
retentionDuration,
timeCreated,
timeLastModified
FROM oci.logging.logs
WHERE logGroupId = '{{ logGroupId }}' -- required
AND region = '{{ region }}' -- required
AND logType = '{{ logType }}'
AND sourceService = '{{ sourceService }}'
AND sourceResource = '{{ sourceResource }}'
AND displayName = '{{ displayName }}'
AND lifecycleState = '{{ lifecycleState }}'
AND page = '{{ page }}'
AND limit = '{{ limit }}'
AND sortBy = '{{ sortBy }}'
AND sortOrder = '{{ sortOrder }}'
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

Creates a log within the specified log group. This call fails if a log group has already been created&lt;br /&gt;with the same displayName or (service, resource, category) triplet.&lt;br /&gt;

```sql
INSERT INTO oci.logging.logs (
configuration,
definedTags,
displayName,
freeformTags,
isEnabled,
logType,
retentionDuration,
logGroupId,
region,
opc-retry-token,
opc-request-id
)
SELECT 
'{{ configuration }}',
'{{ definedTags }}',
'{{ displayName }}' /* required */,
'{{ freeformTags }}',
{{ isEnabled }},
'{{ logType }}' /* required */,
{{ retentionDuration }},
'{{ logGroupId }}',
'{{ region }}',
'{{ opc-retry-token }}',
'{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: logs
  props:
    - name: logGroupId
      value: "{{ logGroupId }}"
      description: Required parameter for the logs resource.
    - name: region
      value: "{{ region }}"
      description: Required parameter for the logs resource.
    - name: configuration
      description: |
        Log object configuration.
      value:
        archiving:
          isEnabled: {{ isEnabled }}
        compartmentId: "{{ compartmentId }}"
        source:
          sourceType: "{{ sourceType }}"
    - name: definedTags
      value: "{{ definedTags }}"
      description: |
        Defined tags for this resource. Each key is predefined and scoped to a
        namespace. For more information, see [Resource Tags](/Content/General/Concepts/resourcetags.htm).
        Example: \`{"Operations": {"CostCenter": "42"}}\`
    - name: displayName
      value: "{{ displayName }}"
      description: |
        The user-friendly display name. This must be unique within the enclosing resource,
        and it's changeable. Avoid entering confidential information.
    - name: freeformTags
      value: "{{ freeformTags }}"
      description: |
        Free-form tags for this resource. Each tag is a simple key-value pair with no
        predefined name, type, or namespace. For more information, see [Resource Tags](/Content/General/Concepts/resourcetags.htm).
        Example: \`{"Department": "Finance"}\`
    - name: isEnabled
      value: {{ isEnabled }}
      description: |
        Whether or not this resource is currently enabled.
      default: true
    - name: logType
      value: "{{ logType }}"
      description: |
        The logType that the log object is for, whether custom or service.
      valid_values: ['CUSTOM', 'SERVICE']
      default: CUSTOM
    - name: retentionDuration
      value: {{ retentionDuration }}
      description: |
        Log retention duration in 30-day increments (30, 60, 90 and so on until 180).
    - name: opc-retry-token
      value: "{{ opc-retry-token }}"
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error, without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error, without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (e.g., if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
    - name: opc-request-id
      value: "{{ opc-request-id }}"
      description: Unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
      description: Unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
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

Updates the existing log object with the associated configuration. This call&lt;br /&gt;      fails if the log object does not exist.&lt;br /&gt;

```sql
REPLACE oci.logging.logs
SET 
configuration = '{{ configuration }}',
definedTags = '{{ definedTags }}',
displayName = '{{ displayName }}',
freeformTags = '{{ freeformTags }}',
isEnabled = {{ isEnabled }},
retentionDuration = {{ retentionDuration }}
WHERE 
logGroupId = '{{ logGroupId }}' --required
AND logId = '{{ logId }}' --required
AND region = '{{ region }}' --required
AND if-match = '{{ if-match}}'
AND opc-request-id = '{{ opc-request-id}}';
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

Deletes the log object in a log group.

```sql
DELETE FROM oci.logging.logs
WHERE logGroupId = '{{ logGroupId }}' --required
AND logId = '{{ logId }}' --required
AND region = '{{ region }}' --required
AND if-match = '{{ if-match }}'
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="change_log_log_group"
    values={[
        { label: 'change_log_log_group', value: 'change_log_log_group' }
    ]}
>
<TabItem value="change_log_log_group">

Moves a log into a different log group within the same tenancy.  When provided, the If-Match is checked against the ETag values of the resource.&lt;br /&gt;

```sql
EXEC oci.logging.logs.change_log_log_group 
@logGroupId='{{ logGroupId }}' --required, 
@logId='{{ logId }}' --required, 
@region='{{ region }}' --required, 
@if-match='{{ if-match }}', 
@opc-request-id='{{ opc-request-id }}' 
@@json=
'{
"targetLogGroupId": "{{ targetLogGroupId }}"
}'
;
```
</TabItem>
</Tabs>

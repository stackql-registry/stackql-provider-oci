--- 
title: byoip_ranges
hide_title: false
hide_table_of_contents: false
keywords:
  - byoip_ranges
  - network
  - oci
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the byoip_ranges resource in the oci network service using SQL"
custom_edit_url: null
image: /img/stackql-oci-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>byoip_ranges</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="byoip_ranges" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="oci.network.byoip_ranges" /></td></tr>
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

The `ByoipRange` resource was retrieved.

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
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the `ByoipRange` resource.</td>
</tr>
<tr>
    <td><CopyableCode code="byoipRangeVcnIpv6Allocations" /></td>
    <td><code>array</code></td>
    <td>A list of `ByoipRangeVcnIpv6AllocationSummary` objects. </td>
</tr>
<tr>
    <td><CopyableCode code="cidrBlock" /></td>
    <td><code>string</code></td>
    <td>The public IPv4 CIDR block being imported from on-premises to the Oracle cloud.</td>
</tr>
<tr>
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the compartment containing the BYOIP CIDR block. </td>
</tr>
<tr>
    <td><CopyableCode code="definedTags" /></td>
    <td><code>object</code></td>
    <td>Defined tags for this resource. Each key is predefined and scoped to a namespace. For more information, see &#91;Resource Tags&#93;(/iaas/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Operations": &#123;"CostCenter": "42"&#125;&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>A user-friendly name. Does not have to be unique, and it's changeable. Avoid entering confidential information. </td>
</tr>
<tr>
    <td><CopyableCode code="freeformTags" /></td>
    <td><code>object</code></td>
    <td>Free-form tags for this resource. Each tag is a simple key-value pair with no predefined name, type, or namespace. For more information, see &#91;Resource Tags&#93;(/iaas/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Department": "Finance"&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="ipv6CidrBlock" /></td>
    <td><code>string</code></td>
    <td>The IPv6 prefix being imported to the Oracle cloud. This prefix must be /48 or larger, and can be subdivided into sub-ranges used across multiple VCNs. A BYOIPv6 prefix can be also assigned across multiple VCNs, and each VCN must be /64 or larger. You may specify a ULA or private IPv6 prefix of /64 or larger to use in the VCN. IPv6-enabled subnets will remain a fixed /64 in size. </td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleDetails" /></td>
    <td><code>string</code></td>
    <td>The `ByoipRange` resource's current status. (CREATING, VALIDATING, PROVISIONED, ACTIVE, FAILED, DELETING, DELETED, ADVERTISING, WITHDRAWING)</td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>The `ByoipRange` resource's current state. (INACTIVE, UPDATING, ACTIVE, DELETING, DELETED)</td>
</tr>
<tr>
    <td><CopyableCode code="originAsn" /></td>
    <td><code>object</code></td>
    <td>Information about the origin asn.</td>
</tr>
<tr>
    <td><CopyableCode code="timeAdvertised" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date and time the `ByoipRange` resource was advertised to the internet by BGP, in the format defined by &#91;RFC3339&#93;(https:​//tools.ietf.org/html/rfc3339).  Example: `2016-08-25T21:10:29.600Z` </td>
</tr>
<tr>
    <td><CopyableCode code="timeCreated" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date and time the `ByoipRange` resource was created, in the format defined by &#91;RFC3339&#93;(https:​//tools.ietf.org/html/rfc3339).  Example: `2016-08-25T21:10:29.600Z` </td>
</tr>
<tr>
    <td><CopyableCode code="timeValidated" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date and time the `ByoipRange` resource was validated, in the format defined by &#91;RFC3339&#93;(https:​//tools.ietf.org/html/rfc3339).  Example: `2016-08-25T21:10:29.600Z` </td>
</tr>
<tr>
    <td><CopyableCode code="timeWithdrawn" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date and time the `ByoipRange` resource was withdrawn from advertisement by BGP to the internet, in the format defined by &#91;RFC3339&#93;(https:​//tools.ietf.org/html/rfc3339).  Example: `2016-08-25T21:10:29.600Z` </td>
</tr>
<tr>
    <td><CopyableCode code="validationToken" /></td>
    <td><code>string</code></td>
    <td>The validation token is an internally-generated ASCII string used in the validation process. See &#91;Importing a CIDR block&#93;(/iaas/Content/Network/Concepts/BYOIP.htm#import_cidr) for details.</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

The list is being retrieved.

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
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the `ByoipRange` resource.</td>
</tr>
<tr>
    <td><CopyableCode code="byoipRangeVcnIpv6Allocations" /></td>
    <td><code>array</code></td>
    <td>A list of `ByoipRangeVcnIpv6AllocationSummary` objects. </td>
</tr>
<tr>
    <td><CopyableCode code="cidrBlock" /></td>
    <td><code>string</code></td>
    <td>The public IPv4 address range you are importing to the Oracle cloud.</td>
</tr>
<tr>
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the compartment containing the `ByoipRange` resource. </td>
</tr>
<tr>
    <td><CopyableCode code="definedTags" /></td>
    <td><code>object</code></td>
    <td>Defined tags for this resource. Each key is predefined and scoped to a namespace. For more information, see &#91;Resource Tags&#93;(/iaas/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Operations": &#123;"CostCenter": "42"&#125;&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>A user-friendly name. Does not have to be unique, and it's changeable. Avoid entering confidential information. </td>
</tr>
<tr>
    <td><CopyableCode code="freeformTags" /></td>
    <td><code>object</code></td>
    <td>Free-form tags for this resource. Each tag is a simple key-value pair with no predefined name, type, or namespace. For more information, see &#91;Resource Tags&#93;(/iaas/Content/General/Concepts/resourcetags.htm).  Example: `&#123;"Department": "Finance"&#125;` </td>
</tr>
<tr>
    <td><CopyableCode code="ipv6CidrBlock" /></td>
    <td><code>string</code></td>
    <td>The IPv6 prefix being imported to the Oracle cloud. This prefix must be /48 or larger, and can  be subdivided into sub-ranges used across multiple VCNs. A BYOIPv6 prefix can be assigned across multiple VCNs, and each VCN must be /64 or larger. You may specify a ULA or private IPv6 prefix of /64 or larger to use in the VCN. IPv6-enabled subnets will remain a fixed /64 in size. </td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleDetails" /></td>
    <td><code>string</code></td>
    <td>The Byoip Range's current lifeCycle substate. (x-obmcs-enumref: #/definitions/ByoipRange/lifecycleDetails)</td>
</tr>
<tr>
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>The `ByoipRange` resource's current state. (x-obmcs-enumref: #/definitions/ByoipRange/lifecycleState)</td>
</tr>
<tr>
    <td><CopyableCode code="timeCreated" /></td>
    <td><code>string (date-time)</code></td>
    <td>The date and time the `ByoipRange` resource was created, in the format defined by &#91;RFC3339&#93;(https:​//tools.ietf.org/html/rfc3339).  Example: `2016-08-25T21:10:29.600Z` </td>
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
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Gets the `ByoipRange` resource. You must specify the &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm).&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-compartmentId"><code>compartmentId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-page"><code>page</code></a>, <a href="#parameter-displayName"><code>displayName</code></a>, <a href="#parameter-lifecycleState"><code>lifecycleState</code></a>, <a href="#parameter-sortBy"><code>sortBy</code></a>, <a href="#parameter-sortOrder"><code>sortOrder</code></a></td>
    <td>Lists the `ByoipRange` resources in the specified compartment.&lt;br /&gt;You can filter the list using query parameters.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-region"><code>region</code></a>, <a href="#parameter-compartmentId"><code>compartmentId</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a></td>
    <td>Creates a subrange of the BYOIP CIDR block.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-if-match"><code>if-match</code></a></td>
    <td>Updates the tags or display name associated to the specified BYOIP CIDR block.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-if-match"><code>if-match</code></a></td>
    <td>Deletes the specified `ByoipRange` resource.&lt;br /&gt;The resource must be in one of the following states: CREATING, PROVISIONED, ACTIVE, or FAILED.&lt;br /&gt;It must not have any subranges currently allocated to a PublicIpPool object or the deletion will fail.&lt;br /&gt;You must specify the &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm).&lt;br /&gt;If the `ByoipRange` resource is currently in the PROVISIONED or ACTIVE state, it will be de-provisioned and then deleted.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#advertise_byoip_range"><CopyableCode code="advertise_byoip_range" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Begins BGP route advertisements for the BYOIP CIDR block you imported to the Oracle Cloud.&lt;br /&gt;The `ByoipRange` resource must be in the PROVISIONED state before the BYOIP CIDR block routes can be advertised with BGP.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#change_compartment"><CopyableCode code="change_compartment" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-compartmentId"><code>compartmentId</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a></td>
    <td>Moves a BYOIP CIDR block to a different compartment. For information&lt;br /&gt;about moving resources between compartments, see&lt;br /&gt;&#91;Moving Resources to a Different Compartment&#93;(/iaas/Content/Identity/Tasks/managingcompartments.htm#moveRes).&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#set_origin_asn"><CopyableCode code="set_origin_asn" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a>, <a href="#parameter-byoasnId"><code>byoasnId</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-opc-retry-token"><code>opc-retry-token</code></a>, <a href="#parameter-if-match"><code>if-match</code></a></td>
    <td>Update BYOIP's origin ASN to byoasn.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#set_origin_asn_to_oracle"><CopyableCode code="set_origin_asn_to_oracle" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a>, <a href="#parameter-if-match"><code>if-match</code></a></td>
    <td>Update prefix's origin ASN to OCI&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#validate_byoip_range"><CopyableCode code="validate_byoip_range" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Submits the BYOIP CIDR block you are importing for validation. Do not submit to Oracle for validation if you have not already&lt;br /&gt;modified the information for the BYOIP CIDR block with your Regional Internet Registry. See &#91;To import a CIDR block&#93;(/iaas/Content/Network/Concepts/BYOIP.htm#import_cidr) for details.&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#withdraw_byoip_range"><CopyableCode code="withdraw_byoip_range" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-byoipRangeId"><code>byoipRangeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Withdraws BGP route advertisement for the BYOIP CIDR block.&lt;br /&gt;</td>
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
<tr id="parameter-byoipRangeId">
    <td><CopyableCode code="byoipRangeId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the `ByoipRange` resource containing the BYOIP CIDR block.</td>
</tr>
<tr id="parameter-compartmentId">
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the compartment.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>OCI region identifier (e.g. us-ashburn-1, ap-sydney-1); resolves from OCI_REGION when not supplied in the query. (default: us-ashburn-1, x-stackQL-envVar: OCI_REGION)</td>
</tr>
<tr id="parameter-displayName">
    <td><CopyableCode code="displayName" /></td>
    <td><code>string</code></td>
    <td>A filter to return only resources that match the given display name exactly. </td>
</tr>
<tr id="parameter-if-match">
    <td><CopyableCode code="if-match" /></td>
    <td><code>string</code></td>
    <td>For optimistic concurrency control. In the PUT or DELETE call for a resource, set the `if-match` parameter to the value of the etag from a previous GET or POST response for that resource. The resource will be updated or deleted only if the etag you provide matches the resource's current etag value. </td>
</tr>
<tr id="parameter-lifecycleState">
    <td><CopyableCode code="lifecycleState" /></td>
    <td><code>string</code></td>
    <td>A filter to return only resources that match the given lifecycle state name exactly. </td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>For list pagination. The maximum number of results per page, or items to return in a paginated "List" call. For important details about how pagination works, see &#91;List Pagination&#93;(/iaas/Content/API/Concepts/usingapi.htm#nine).  Example: `50` </td>
</tr>
<tr id="parameter-opc-request-id">
    <td><CopyableCode code="opc-request-id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. </td>
</tr>
<tr id="parameter-opc-retry-token">
    <td><CopyableCode code="opc-retry-token" /></td>
    <td><code>string</code></td>
    <td>A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (for example, if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). </td>
</tr>
<tr id="parameter-page">
    <td><CopyableCode code="page" /></td>
    <td><code>string</code></td>
    <td>For list pagination. The value of the `opc-next-page` response header from the previous "List" call. For important details about how pagination works, see &#91;List Pagination&#93;(/iaas/Content/API/Concepts/usingapi.htm#nine). </td>
</tr>
<tr id="parameter-sortBy">
    <td><CopyableCode code="sortBy" /></td>
    <td><code>string</code></td>
    <td>The field to sort by. You can provide one sort order (`sortOrder`). Default order for TIMECREATED is descending. Default order for DISPLAYNAME is ascending. The DISPLAYNAME sort order is case sensitive.  **Note:** In general, some "List" operations (for example, `ListInstances`) let you optionally filter by availability domain if the scope of the resource type is within a single availability domain. If you call one of these "List" operations without specifying an availability domain, the resources are grouped by availability domain, then sorted. </td>
</tr>
<tr id="parameter-sortOrder">
    <td><CopyableCode code="sortOrder" /></td>
    <td><code>string</code></td>
    <td>The sort order to use, either ascending (`ASC`) or descending (`DESC`). The DISPLAYNAME sort order is case sensitive. </td>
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

Gets the `ByoipRange` resource. You must specify the &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm).&lt;br /&gt;

```sql
SELECT
id,
byoipRangeVcnIpv6Allocations,
cidrBlock,
compartmentId,
definedTags,
displayName,
freeformTags,
ipv6CidrBlock,
lifecycleDetails,
lifecycleState,
originAsn,
timeAdvertised,
timeCreated,
timeValidated,
timeWithdrawn,
validationToken
FROM oci.network.byoip_ranges
WHERE byoipRangeId = '{{ byoipRangeId }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="list">

Lists the `ByoipRange` resources in the specified compartment.&lt;br /&gt;You can filter the list using query parameters.&lt;br /&gt;

```sql
SELECT
id,
byoipRangeVcnIpv6Allocations,
cidrBlock,
compartmentId,
definedTags,
displayName,
freeformTags,
ipv6CidrBlock,
lifecycleDetails,
lifecycleState,
timeCreated
FROM oci.network.byoip_ranges
WHERE compartmentId = '{{ compartmentId }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
AND limit = '{{ limit }}'
AND page = '{{ page }}'
AND displayName = '{{ displayName }}'
AND lifecycleState = '{{ lifecycleState }}'
AND sortBy = '{{ sortBy }}'
AND sortOrder = '{{ sortOrder }}'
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

Creates a subrange of the BYOIP CIDR block.&lt;br /&gt;

```sql
INSERT INTO oci.network.byoip_ranges (
cidrBlock,
compartmentId,
definedTags,
displayName,
freeformTags,
ipv6CidrBlock,
region,
opc-request-id,
opc-retry-token
)
SELECT 
'{{ cidrBlock }}',
'{{ compartmentId }}' /* required */,
'{{ definedTags }}',
'{{ displayName }}',
'{{ freeformTags }}',
'{{ ipv6CidrBlock }}',
'{{ region }}',
'{{ opc-request-id }}',
'{{ opc-retry-token }}'
RETURNING
id,
byoipRangeVcnIpv6Allocations,
cidrBlock,
compartmentId,
definedTags,
displayName,
freeformTags,
ipv6CidrBlock,
lifecycleDetails,
lifecycleState,
originAsn,
timeAdvertised,
timeCreated,
timeValidated,
timeWithdrawn,
validationToken
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: byoip_ranges
  props:
    - name: region
      value: "{{ region }}"
      description: Required parameter for the byoip_ranges resource.
    - name: cidrBlock
      value: "{{ cidrBlock }}"
      description: |
        The BYOIP CIDR block. You can assign some or all of it to a public IP pool after it is validated.
        Example: \`10.0.1.0/24\`
    - name: compartmentId
      value: "{{ compartmentId }}"
      description: |
        The [OCID](/iaas/Content/General/Concepts/identifiers.htm) of the compartment containing the BYOIP CIDR block.
    - name: definedTags
      value: "{{ definedTags }}"
      description: |
        Defined tags for this resource. Each key is predefined and scoped to a
        namespace. For more information, see [Resource Tags](/iaas/Content/General/Concepts/resourcetags.htm).
        Example: \`{"Operations": {"CostCenter": "42"}}\`
    - name: displayName
      value: "{{ displayName }}"
      description: |
        A user-friendly name. Does not have to be unique, and it's changeable.
        Avoid entering confidential information.
    - name: freeformTags
      value: "{{ freeformTags }}"
      description: |
        Free-form tags for this resource. Each tag is a simple key-value pair with no
        predefined name, type, or namespace. For more information, see [Resource Tags](/iaas/Content/General/Concepts/resourcetags.htm).
        Example: \`{"Department": "Finance"}\`
    - name: ipv6CidrBlock
      value: "{{ ipv6CidrBlock }}"
      description: |
        The BYOIPv6 prefix. You can assign some or all of it to a VCN after it is validated.
    - name: opc-request-id
      value: "{{ opc-request-id }}"
      description: Unique identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
      description: Unique identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. 
    - name: opc-retry-token
      value: "{{ opc-retry-token }}"
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (for example, if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
      description: A token that uniquely identifies a request so it can be retried in case of a timeout or server error without risk of executing that same action again. Retry tokens expire after 24 hours, but can be invalidated before then due to conflicting operations (for example, if a resource has been deleted and purged from the system, then a retry of the original creation request may be rejected). 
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

Updates the tags or display name associated to the specified BYOIP CIDR block.&lt;br /&gt;

```sql
REPLACE oci.network.byoip_ranges
SET 
definedTags = '{{ definedTags }}',
displayName = '{{ displayName }}',
freeformTags = '{{ freeformTags }}'
WHERE 
byoipRangeId = '{{ byoipRangeId }}' --required
AND region = '{{ region }}' --required
AND opc-request-id = '{{ opc-request-id}}'
AND if-match = '{{ if-match}}'
RETURNING
id,
byoipRangeVcnIpv6Allocations,
cidrBlock,
compartmentId,
definedTags,
displayName,
freeformTags,
ipv6CidrBlock,
lifecycleDetails,
lifecycleState,
originAsn,
timeAdvertised,
timeCreated,
timeValidated,
timeWithdrawn,
validationToken;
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

Deletes the specified `ByoipRange` resource.&lt;br /&gt;The resource must be in one of the following states: CREATING, PROVISIONED, ACTIVE, or FAILED.&lt;br /&gt;It must not have any subranges currently allocated to a PublicIpPool object or the deletion will fail.&lt;br /&gt;You must specify the &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm).&lt;br /&gt;If the `ByoipRange` resource is currently in the PROVISIONED or ACTIVE state, it will be de-provisioned and then deleted.&lt;br /&gt;

```sql
DELETE FROM oci.network.byoip_ranges
WHERE byoipRangeId = '{{ byoipRangeId }}' --required
AND region = '{{ region }}' --required
AND opc-request-id = '{{ opc-request-id }}'
AND if-match = '{{ if-match }}'
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

<Tabs
    defaultValue="advertise_byoip_range"
    values={[
        { label: 'advertise_byoip_range', value: 'advertise_byoip_range' },
        { label: 'change_compartment', value: 'change_compartment' },
        { label: 'set_origin_asn', value: 'set_origin_asn' },
        { label: 'set_origin_asn_to_oracle', value: 'set_origin_asn_to_oracle' },
        { label: 'validate_byoip_range', value: 'validate_byoip_range' },
        { label: 'withdraw_byoip_range', value: 'withdraw_byoip_range' }
    ]}
>
<TabItem value="advertise_byoip_range">

Begins BGP route advertisements for the BYOIP CIDR block you imported to the Oracle Cloud.&lt;br /&gt;The `ByoipRange` resource must be in the PROVISIONED state before the BYOIP CIDR block routes can be advertised with BGP.&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.advertise_byoip_range 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="change_compartment">

Moves a BYOIP CIDR block to a different compartment. For information&lt;br /&gt;about moving resources between compartments, see&lt;br /&gt;&#91;Moving Resources to a Different Compartment&#93;(/iaas/Content/Identity/Tasks/managingcompartments.htm#moveRes).&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.change_compartment 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}', 
@opc-retry-token='{{ opc-retry-token }}' 
@@json=
'{
"compartmentId": "{{ compartmentId }}"
}'
;
```
</TabItem>
<TabItem value="set_origin_asn">

Update BYOIP's origin ASN to byoasn.&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.set_origin_asn 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}', 
@opc-retry-token='{{ opc-retry-token }}', 
@if-match='{{ if-match }}' 
@@json=
'{
"asPathPrependLength": {{ asPathPrependLength }}, 
"byoasnId": "{{ byoasnId }}"
}'
;
```
</TabItem>
<TabItem value="set_origin_asn_to_oracle">

Update prefix's origin ASN to OCI&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.set_origin_asn_to_oracle 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}', 
@if-match='{{ if-match }}'
;
```
</TabItem>
<TabItem value="validate_byoip_range">

Submits the BYOIP CIDR block you are importing for validation. Do not submit to Oracle for validation if you have not already&lt;br /&gt;modified the information for the BYOIP CIDR block with your Regional Internet Registry. See &#91;To import a CIDR block&#93;(/iaas/Content/Network/Concepts/BYOIP.htm#import_cidr) for details.&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.validate_byoip_range 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="withdraw_byoip_range">

Withdraws BGP route advertisement for the BYOIP CIDR block.&lt;br /&gt;

```sql
EXEC oci.network.byoip_ranges.withdraw_byoip_range 
@byoipRangeId='{{ byoipRangeId }}' --required, 
@region='{{ region }}' --required, 
@opc-request-id='{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>

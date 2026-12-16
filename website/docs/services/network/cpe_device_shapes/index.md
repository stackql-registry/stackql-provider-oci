--- 
title: cpe_device_shapes
hide_title: false
hide_table_of_contents: false
keywords:
  - cpe_device_shapes
  - network
  - oci
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the cpe_device_shapes resource in the oci network service using SQL"
custom_edit_url: null
image: /img/stackql-oci-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>cpe_device_shapes</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="cpe_device_shapes" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="oci.network.cpe_device_shapes" /></td></tr>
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

The parameters is being retrieved.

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
    <td><CopyableCode code="cpeDeviceInfo" /></td>
    <td><code>object</code></td>
    <td>Basic information about a particular CPE device type.</td>
</tr>
<tr>
    <td><CopyableCode code="cpeDeviceShapeId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the CPE device shape. This value uniquely identifies the type of CPE device. </td>
</tr>
<tr>
    <td><CopyableCode code="parameters" /></td>
    <td><code>array</code></td>
    <td>For certain CPE devices types, the customer can provide answers to questions that are specific to the device type. This attribute contains a list of those questions. The Networking service merges the answers with other information and renders a set of CPE configuration content. To provide the answers, use &#91;UpdateTunnelCpeDeviceConfig&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/UpdateTunnelCpeDeviceConfig). </td>
</tr>
<tr>
    <td><CopyableCode code="template" /></td>
    <td><code>string</code></td>
    <td>A template of CPE device configuration information that will be merged with the customer's answers to the questions to render the final CPE device configuration content. Also see:    * &#91;GetCpeDeviceConfigContent&#93;(#/en/iaas/latest/Cpe/GetCpeDeviceConfigContent)   * &#91;GetIpsecCpeDeviceConfigContent&#93;(#/en/iaas/latest/IPSecConnection/GetIpsecCpeDeviceConfigContent)   * &#91;GetTunnelCpeDeviceConfigContent&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/GetTunnelCpeDeviceConfigContent) </td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A summary of information about a particular CPE device type. Compare with&lt;br /&gt;&#91;CpeDeviceShapeDetail&#93;(#/en/iaas/latest/CpeDeviceShapeDetail/).&lt;br /&gt;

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
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the CPE device shape. This value uniquely identifies the type of CPE device. </td>
</tr>
<tr>
    <td><CopyableCode code="cpeDeviceInfo" /></td>
    <td><code>object</code></td>
    <td>Basic information about a particular CPE device type.</td>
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
    <td><a href="#parameter-cpeDeviceShapeId"><code>cpeDeviceShapeId</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Gets the detailed information about the specified CPE device type. This might include a set of questions&lt;br /&gt;that are specific to the particular CPE device type. The customer must supply answers to those questions&lt;br /&gt;(see &#91;UpdateTunnelCpeDeviceConfig&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/UpdateTunnelCpeDeviceConfig)).&lt;br /&gt;The service merges the answers with a template of other information for the CPE device type. The following&lt;br /&gt;operations return the merged content:&lt;br /&gt;&lt;br /&gt;  * &#91;GetCpeDeviceConfigContent&#93;(#/en/iaas/latest/Cpe/GetCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetIpsecCpeDeviceConfigContent&#93;(#/en/iaas/latest/IPSecConnection/GetIpsecCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetTunnelCpeDeviceConfigContent&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/GetTunnelCpeDeviceConfigContent)&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-page"><code>page</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Lists the CPE device types that the Networking service provides CPE configuration&lt;br /&gt;content for (example: Cisco ASA). The content helps a network engineer configure&lt;br /&gt;the actual CPE device represented by a &#91;Cpe&#93;(#/en/iaas/latest/Cpe/) object.&lt;br /&gt;&lt;br /&gt;If you want to generate CPE configuration content for one of the returned CPE device types,&lt;br /&gt;ensure that the &#91;Cpe&#93;(#/en/iaas/latest/Cpe/) object's `cpeDeviceShapeId` attribute is set&lt;br /&gt;to the CPE device type's &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) (returned by this operation).&lt;br /&gt;&lt;br /&gt;For information about generating CPE configuration content, see these operations:&lt;br /&gt;&lt;br /&gt;  * &#91;GetCpeDeviceConfigContent&#93;(#/en/iaas/latest/Cpe/GetCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetIpsecCpeDeviceConfigContent&#93;(#/en/iaas/latest/IPSecConnection/GetIpsecCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetTunnelCpeDeviceConfigContent&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/GetTunnelCpeDeviceConfigContent)&lt;br /&gt;</td>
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
<tr id="parameter-cpeDeviceShapeId">
    <td><CopyableCode code="cpeDeviceShapeId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) of the CPE device shape.</td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>OCI region identifier (e.g. us-ashburn-1, ap-sydney-1); resolves from OCI_REGION when not supplied in the query. (default: us-ashburn-1, x-stackQL-envVar: OCI_REGION)</td>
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
<tr id="parameter-page">
    <td><CopyableCode code="page" /></td>
    <td><code>string</code></td>
    <td>For list pagination. The value of the `opc-next-page` response header from the previous "List" call. For important details about how pagination works, see &#91;List Pagination&#93;(/iaas/Content/API/Concepts/usingapi.htm#nine). </td>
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

Gets the detailed information about the specified CPE device type. This might include a set of questions&lt;br /&gt;that are specific to the particular CPE device type. The customer must supply answers to those questions&lt;br /&gt;(see &#91;UpdateTunnelCpeDeviceConfig&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/UpdateTunnelCpeDeviceConfig)).&lt;br /&gt;The service merges the answers with a template of other information for the CPE device type. The following&lt;br /&gt;operations return the merged content:&lt;br /&gt;&lt;br /&gt;  * &#91;GetCpeDeviceConfigContent&#93;(#/en/iaas/latest/Cpe/GetCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetIpsecCpeDeviceConfigContent&#93;(#/en/iaas/latest/IPSecConnection/GetIpsecCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetTunnelCpeDeviceConfigContent&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/GetTunnelCpeDeviceConfigContent)&lt;br /&gt;

```sql
SELECT
cpeDeviceInfo,
cpeDeviceShapeId,
parameters,
template
FROM oci.network.cpe_device_shapes
WHERE cpeDeviceShapeId = '{{ cpeDeviceShapeId }}' -- required
AND region = '{{ region }}' -- required
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
<TabItem value="list">

Lists the CPE device types that the Networking service provides CPE configuration&lt;br /&gt;content for (example: Cisco ASA). The content helps a network engineer configure&lt;br /&gt;the actual CPE device represented by a &#91;Cpe&#93;(#/en/iaas/latest/Cpe/) object.&lt;br /&gt;&lt;br /&gt;If you want to generate CPE configuration content for one of the returned CPE device types,&lt;br /&gt;ensure that the &#91;Cpe&#93;(#/en/iaas/latest/Cpe/) object's `cpeDeviceShapeId` attribute is set&lt;br /&gt;to the CPE device type's &#91;OCID&#93;(/iaas/Content/General/Concepts/identifiers.htm) (returned by this operation).&lt;br /&gt;&lt;br /&gt;For information about generating CPE configuration content, see these operations:&lt;br /&gt;&lt;br /&gt;  * &#91;GetCpeDeviceConfigContent&#93;(#/en/iaas/latest/Cpe/GetCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetIpsecCpeDeviceConfigContent&#93;(#/en/iaas/latest/IPSecConnection/GetIpsecCpeDeviceConfigContent)&lt;br /&gt;  * &#91;GetTunnelCpeDeviceConfigContent&#93;(#/en/iaas/latest/TunnelCpeDeviceConfig/GetTunnelCpeDeviceConfigContent)&lt;br /&gt;

```sql
SELECT
id,
cpeDeviceInfo
FROM oci.network.cpe_device_shapes
WHERE region = '{{ region }}' -- required
AND limit = '{{ limit }}'
AND page = '{{ page }}'
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>

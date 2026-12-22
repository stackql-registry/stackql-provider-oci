--- 
title: events
hide_title: false
hide_table_of_contents: false
keywords:
  - events
  - audit
  - oci
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the events resource in the oci audit service using SQL"
custom_edit_url: null
image: /img/stackql-oci-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>events</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="events" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="oci.audit.events" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

All the attributes of an audit event. For more information, see &#91;Viewing Audit Log Events&#93;(/iaas/Content/Audit/Tasks/viewinglogevents.htm).<br />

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
    <td><CopyableCode code="cloudEventsVersion" /></td>
    <td><code>string</code></td>
    <td>The version of the CloudEvents specification. The structure of the envelope follows the &#91;CloudEvents&#93;(https:​//github.com/cloudevents/spec) industry standard format hosted by the &#91;Cloud Native Computing Foundation ( CNCF)&#93;(https:​//www.cncf.io/).  Audit uses version 0.1 specification of the CloudEvents event envelope.  Example: `0.1` </td>
</tr>
<tr>
    <td><CopyableCode code="contentType" /></td>
    <td><code>string</code></td>
    <td>The content type of the data contained in `data`.  Example: `application/json` </td>
</tr>
<tr>
    <td><CopyableCode code="data" /></td>
    <td><code>object</code></td>
    <td>The payload of the event. Information within `data` comes from the resource emitting the event.  (x-example: &#123;<br />  "eventGroupingId": null,<br />  "eventName": "GetInstance",<br />  "compartmentId": "ocid1.tenancy.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />  "compartmentName": "compartmentA",<br />  "resourceName": "my_instance",<br />  "resourceId": "ocid1.instance.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />  "availabilityDomain": "&lt;availability_domain&gt;",<br />  "freeformTags": null,<br />  "definedTags": null,<br />  "identity": &#123;<br />    "principalName": "ExampleName",<br />    "principalId": "ocid1.user.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />    "authType": "natv",<br />    "callerName": null,<br />    "callerId": null,<br />    "tenantId": "ocid1.tenancy.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />    "ipAddress": "172.24.80.88",<br />    "credentials": null,<br />    "userAgent": "Jersey/2.23 (HttpUrlConnection 1.8.0_212)",<br />    "consoleSessionId": null<br />  &#125;,<br />  "request": &#123;<br />    "id": "&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />    "path": "/20160918/instances/ocid1.instance.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />    "action": "GET",<br />    "parameters": &#123;&#125;,<br />    "headers": &#123;<br />      "opc-principal": &#91;<br />        "&#123;\"tenantId\":\"ocid1.tenancy.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;\",\"subjectId\":\"ocid1.user.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;\",\"claims\":&#91;&#123;\"key\":\"pstype\",\"value\":\"natv\",\"issuer\":\"authService.oracle.com\"&#125;,&#123;\"key\":\"h_host\",\"value\":\"iaas.r2.oracleiaas.com\",\"issuer\":\"h\"&#125;,&#123;\"key\":\"h_opc-request-id\",\"value\":\"&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;\",\"issuer\":\"h\"&#125;,&#123;\"key\":\"ptype\",\"value\":\"user\",\"issuer\":\"authService.oracle.com\"&#125;,&#123;\"key\":\"h_date\",\"value\":\"Wed, 18 Sep 2019 00:10:58 UTC\",\"issuer\":\"h\"&#125;,&#123;\"key\":\"h_accept\",\"value\":\"application/json\",\"issuer\":\"h\"&#125;,&#123;\"key\":\"authorization\",\"value\":\"Signature headers=\\\"date (request-target) host accept opc-request-id\\\",keyId=\\\"ocid1.tenancy.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;/ocid1.user.oc1..&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;/8c:b4:5f:18:e7:ec:db:08:b8:fa:d2:2a:7d:11:76:ac\\\",algorithm=\\\"rsa-pss-sha256\\\",signature=\\\"&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;\\\",version=\\\"1\\\"\",\"issuer\":\"h\"&#125;,&#123;\"key\":\"h_(request-target)\",\"value\":\"get /20160918/instances/ocid1.instance.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;\",\"issuer\":\"h\"&#125;&#93;&#125;"<br />      &#93;,<br />      "Accept": &#91;<br />        "application/json"<br />      &#93;,<br />      "X-Oracle-Auth-Client-CN": &#91;<br />        "splat-proxy-se-02302.node.ad2.r2"<br />      &#93;,<br />      "X-Forwarded-Host": &#91;<br />        "compute-api.svc.ad1.r2"<br />      &#93;,<br />      "Connection": &#91;<br />        "close"<br />      &#93;,<br />      "User-Agent": &#91;<br />        "Jersey/2.23 (HttpUrlConnection 1.8.0_212)"<br />      &#93;,<br />      "X-Forwarded-For": &#91;<br />        "172.24.80.88"<br />      &#93;,<br />      "X-Real-IP": &#91;<br />        "172.24.80.88"<br />      &#93;,<br />      "oci-original-url": &#91;<br />        "https:​//iaas.r2.oracleiaas.com/20160918/instances/ocid1.instance.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;"<br />      &#93;,<br />      "opc-request-id": &#91;<br />        "&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;"<br />      &#93;,<br />      "Date": &#91;<br />        "Wed, 18 Sep 2019 00:10:58 UTC"<br />      &#93;<br />    &#125;<br />  &#125;,<br />  "response": &#123;<br />    "status": "200",<br />    "responseTime": "2019-09-18T00:10:59.278Z",<br />    "headers": &#123;<br />      "ETag": &#91;<br />        "&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;"<br />      &#93;,<br />      "Connection": &#91;<br />        "close"<br />      &#93;,<br />      "Content-Length": &#91;<br />        "1828"<br />      &#93;,<br />      "opc-request-id": &#91;<br />        "&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;"<br />      &#93;,<br />      "Date": &#91;<br />        "Wed, 18 Sep 2019 00:10:59 GMT"<br />      &#93;,<br />      "Content-Type": &#91;<br />        "application/json"<br />      &#93;<br />    &#125;,<br />    "payload": &#123;<br />      "resourceName": "my_instance",<br />      "id": "ocid1.instance.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;"<br />    &#125;,<br />    "message": null<br />  &#125;,<br />  "stateChange": &#123;<br />    "previous": null,<br />    "current": null<br />  &#125;,<br />  "additionalDetails": &#123;<br />    "imageId": "ocid1.image.oc1.phx.&lt;var&gt;&lt;unique_ID&gt;&lt;/var&gt;",<br />    "shape": "VM.Standard1.1",<br />    "type": "CustomerVmi"<br />  &#125;<br />&#125;<br />)</td>
</tr>
<tr>
    <td><CopyableCode code="eventId" /></td>
    <td><code>string</code></td>
    <td>The GUID of the event. </td>
</tr>
<tr>
    <td><CopyableCode code="eventTime" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the event occurred, expressed in &#91;RFC 3339&#93;(https:​//tools.ietf.org/html/rfc3339) timestamp format.  Example: `2019-09-18T00:10:59.252Z` </td>
</tr>
<tr>
    <td><CopyableCode code="eventType" /></td>
    <td><code>string</code></td>
    <td>The type of event that happened.  The service that produces the event can also add, remove, or change the meaning of a field. A service implementing these type changes would publish a new version of an `eventType` and revise the `eventTypeVersion` field.  Example: `com.oraclecloud.ComputeApi.GetInstance` </td>
</tr>
<tr>
    <td><CopyableCode code="eventTypeVersion" /></td>
    <td><code>string</code></td>
    <td>The version of the event type. This version applies to the payload of the event, not the envelope. Use `cloudEventsVersion` to determine the version of the envelope.  Example: `2.0` </td>
</tr>
<tr>
    <td><CopyableCode code="source" /></td>
    <td><code>string</code></td>
    <td>The source of the event.  Example: `ComputeApi` </td>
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
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-compartmentId"><code>compartmentId</code></a>, <a href="#parameter-startTime"><code>startTime</code></a>, <a href="#parameter-endTime"><code>endTime</code></a>, <a href="#parameter-region"><code>region</code></a></td>
    <td><a href="#parameter-page"><code>page</code></a>, <a href="#parameter-opc-request-id"><code>opc-request-id</code></a></td>
    <td>Returns all the audit events processed for the specified compartment within the specified<br />time range.<br /></td>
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
<tr id="parameter-compartmentId">
    <td><CopyableCode code="compartmentId" /></td>
    <td><code>string</code></td>
    <td>The &#91;OCID&#93;(/Content/General/Concepts/identifiers.htm) of the compartment.</td>
</tr>
<tr id="parameter-endTime">
    <td><CopyableCode code="endTime" /></td>
    <td><code>string (date-time)</code></td>
    <td>Returns events that were processed before this end date and time, expressed in &#91;RFC 3339&#93;(https:​//tools.ietf.org/html/rfc3339) timestamp format.  For example, a start value of `2017-01-01T00:00:00Z` and an end value of `2017-01-02T00:00:00Z` will retrieve a list of all events processed on January 1, 2017. Similarly, a start value of `2017-01-01T00:00:00Z` and an end value of `2017-02-01T00:00:00Z` will result in a list of all events processed between January 1, 2017 and January 31, 2017. You can specify a value with granularity to the minute. Seconds (and milliseconds, if included) must be set to `0`. </td>
</tr>
<tr id="parameter-region">
    <td><CopyableCode code="region" /></td>
    <td><code>string</code></td>
    <td>OCI region identifier (e.g. us-ashburn-1, ap-sydney-1); resolves from OCI_REGION when not supplied in the query. (default: us-ashburn-1, x-stackQL-envVar: OCI_REGION)</td>
</tr>
<tr id="parameter-startTime">
    <td><CopyableCode code="startTime" /></td>
    <td><code>string (date-time)</code></td>
    <td>Returns events that were processed at or after this start date and time, expressed in &#91;RFC 3339&#93;(https:​//tools.ietf.org/html/rfc3339) timestamp format.  For example, a start value of `2017-01-15T11:30:00Z` will retrieve a list of all events processed since 30 minutes after the 11th hour of January 15, 2017, in Coordinated Universal Time (UTC). You can specify a value with granularity to the minute. Seconds (and milliseconds, if included) must be set to `0`. </td>
</tr>
<tr id="parameter-opc-request-id">
    <td><CopyableCode code="opc-request-id" /></td>
    <td><code>string</code></td>
    <td>Unique Oracle-assigned identifier for the request. If you need to contact Oracle about a particular request, please provide the request ID. </td>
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
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Returns all the audit events processed for the specified compartment within the specified<br />time range.<br />

```sql
SELECT
cloudEventsVersion,
contentType,
data,
eventId,
eventTime,
eventType,
eventTypeVersion,
source
FROM oci.audit.events
WHERE compartmentId = '{{ compartmentId }}' -- required
AND startTime = '{{ startTime }}' -- required
AND endTime = '{{ endTime }}' -- required
AND region = '{{ region }}' -- required
AND page = '{{ page }}'
AND opc-request-id = '{{ opc-request-id }}'
;
```
</TabItem>
</Tabs>

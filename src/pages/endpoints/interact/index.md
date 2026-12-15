---
title: Interact endpoint (interactive collection)
description: Learn how the Adobe Experience Platform Edge Network API performs interactive data collection.
---

# Interact endpoint (interactive collection)

The `interact` endpoint sends a single event to a datastream. When sending an event to this endpoint, a response is returned that can contain content from Edge Network services. These types of interactions are valuable for both collecting data and personalizing content.

This endpoint does not support batch events. If you need to queue events or send multiple events simultaneously, use the [`collect`](../collect/index.md) endpoint instead.

This endpoint supports both [authenticated](../../getting-started/authentication.md) and non-authenticated events. The payloads for each endpoint use an identical format. Make sure that you use the correct endpoint for your organization's use case.

* Authenticated: **`POST https://server.adobedc.net/ee/v2/interact?datastreamId={Datastream ID}`**
* Non-authenticated: **`POST https://edge.adobedc.net/ee/v2/interact?datastreamId={Datastream ID}`**

## Identity requirements

Identity handling depends on which endpoint you call, not on whether your code runs in a browser or on a server. Each event must have an identity that the Edge Network can use as the primary identity. You can meet this requirement in either of the following ways:

* Set `"primary": true` on one identity in `event.xdm.identityMap`, such as a hashed email address or a CRM ID.
* Include an ECID or a first-party device ID (FPID) in `event.xdm.identityMap`. When no identity is marked as primary, the Edge Network uses the ECID as the primary identity. If you send an FPID, the Edge Network derives an ECID from it and uses that ECID instead. The FPID itself is never used as the primary identity.

The way that the Edge Network handles an event without an identity depends on the endpoint:

* **Authenticated requests** (`server.adobedc.net`): The Edge Network does not read browser cookies or generate an ECID. If the event does not have a primary identity (for example, it contains only an email address that is not marked as primary), the Edge Network rejects it with error code [`EXEG-0306-400`](../../getting-started/error-codes.md#identity-and-consent-errors).
* **Non-authenticated requests** (`edge.adobedc.net`): The Edge Network generates a new ECID and uses it as the primary identity. API calls do not carry the identity cookies that a browser stores, so every request without an identity creates a new ECID and counts as a new visitor. To identify the same device across requests, send the same FPID on each request, or include the visitor's ECID in `identityMap`.

FPIDs are optional. Use them when you want to manage your own device identifier: the Edge Network always derives the same ECID from the same FPID within your organization, so the device keeps a consistent ECID across requests. Generate each FPID as a UUIDv4 value. See [First-party device IDs](https://experienceleague.adobe.com/en/docs/experience-platform/collection/identity/fpid) and [Using identityMap](https://experienceleague.adobe.com/en/docs/experience-platform/collection/identity/identity-map) for more information.

## Sample API calls

<CodeBlock slots="heading, code" repeat="3" languages="CURL,CURL,JSON"/>

#### Non-authenticated request

```sh
curl -X POST "https://edge.adobedc.net/ee/v2/interact?datastreamId={DATASTREAM_ID}"
-H "Content-Type: application/json" 
-d '{
  "event": {
    "xdm": {
      "identityMap": {
        "Email_LC_SHA256": [
          {
            "id": "0c7e6[...]e8a3b",
            "primary": true
          }
        ]
      },
      "eventType": "web.webpagedetails.pageViews",
      "web": {
        "webPageDetails": {
          "URL": "https://example.com/",
          "name": "home-demo-Home Page"
        }
      },
      "timestamp": "YYYY-08-09T14:09:20.859Z"
    },
    "data": {
      "prop1": "custom value"
    }
  }
}'
```

#### Authenticated request

```sh
curl -X POST "https://server.adobedc.net/ee/v2/interact?datastreamId={DATASTREAM_ID}" 
-H "Authorization: Bearer {TOKEN}" 
-H "x-gw-ims-org-id: {ORG_ID}" 
-H "x-api-key: {API_KEY}" 
-H "Content-Type: application/json" 
-d '{
  "event": {
    "xdm": {
      "identityMap": {
        "Email_LC_SHA256": [
          {
            "id": "0c7e6[...]e8a3b",
            "primary": true
          }
        ]
      },
      "eventType": "web.webpagedetails.pageViews",
      "web": {
        "webPageDetails": {
          "URL": "https://example.com/",
          "name": "home-demo-Home Page"
        }
      },
      "timestamp": "YYYY-08-09T14:09:20.859Z"
    },
    "data": {
      "prop1": "custom value"
    }
  }
}'
```

#### Response

```json
{
  "requestId": "60a2f[...]2294d",
  "handle": [
    {
      "payload": [
        {
          "scope": "Target",
          "hint": "35",
          "ttlSeconds": 1800
        },
        {
          "scope": "AAM",
          "hint": "9",
          "ttlSeconds": 1800
        },
        {
          "scope": "EdgeNetwork",
          "hint": "or2",
          "ttlSeconds": 1800
        }
      ],
      "type": "locationHint:result"
    },
    {
      "payload": [
        {
          "key": "kndctr_53A[...]C99_AdobeOrg_identity",
          "value": "CiYzM[...]snTI=",
          "maxAge": 34128000
        },
        {
          "key": "kndctr_53A[...]C99_AdobeOrg_cluster",
          "value": "or2",
          "maxAge": 1800
        }
      ],
      "type": "state:store"
    }
  ]
}
```

The following query string parameters are available for this endpoint:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `datastreamId` | `String` | Yes | The ID of the datastream used by the data collection endpoint. |
| `requestId` | `String` | No | Provide an external request tracing ID. The Edge Network always appends an entropy suffix, so the `requestId` in the response always differs from the supplied value (format: `<requestId>-<entropy>`). If none is provided, the Edge Network generates a UUID and appends the entropy suffix. Match on the prefix of the returned value when correlating requests to responses. |

A successful response returns HTTP status `200 OK`, with one or more `Handle` objects, depending on the real-time edge services enabled in the datastream configuration.

The `locationHint:result` handle in the response identifies the edge server that processed the request. To keep subsequent requests in the same session on that server, include the value in the URL path. See [Location hints](../../getting-started/location-hints.md) for details.

---
title: Collect endpoint (non-interactive collection)
description: Learn how the Adobe Experience Platform Edge Network API performs non-interactive data collection.
---
# Collect endpoint (non-interactive collection)

The `collect` endpoint sends a batch of events to a datastream.

Use this endpoint when events are queued locally for a short period of time. For example, in mobile applications where a lack of network connection is common.

This endpoint supports both [authenticated](../../getting-started/authentication.md) and non-authenticated events. The payload for each endpoint use an identical format. Make sure that you use the correct endpoint for your organization's use case.

* Authenticated: **`POST https://server.adobedc.net/ee/v2/collect?datastreamId={Datastream ID}`**
* Non-authenticated: **`POST https://edge.adobedc.net/ee/v2/collect?datastreamId={Datastream ID}`**

## Identity requirements

Unlike the [`interact`](../interact/index.md) endpoint, the `collect` endpoint never generates an ECID, on either authenticated or non-authenticated requests. Each event in the `events` array must provide its own identity that the Edge Network can use as the primary identity. You can meet this requirement in either of the following ways:

* Set `"primary": true` on one identity in the event's `xdm.identityMap`, such as a hashed email address or a CRM ID.
* Include an ECID or a first-party device ID (FPID) in the event's `xdm.identityMap`. When no identity is marked as primary, the Edge Network uses the ECID as the primary identity. If you send an FPID, the Edge Network derives an ECID from it and uses that ECID instead.

Other identities that are not marked as primary, such as an email address on its own, do not meet this requirement.

Events in the same batch do not need to belong to the same visitor, so each event can contain different identities. Do not assume that an identity in one event applies to other events in the batch. If any event does not have a primary identity, the Edge Network rejects the entire request with a `400 Bad Request` status and error code [`EXEG-0306-400`](../../getting-started/error-codes.md#identity-and-consent-errors). The error detail identifies the index of the event that is missing a primary identity.

The examples below use FPIDs, but FPIDs are optional. Use the identity that fits your use case. If you use FPIDs, generate each one as a UUIDv4 value and send the same value on every event from the same device. See [First-party device IDs](https://experienceleague.adobe.com/en/docs/experience-platform/collection/identity/fpid) for more information.

## Sample API calls

<CodeBlock slots="heading, code" repeat="3" languages="CURL,CURL,JSON"/>

#### Non-authenticated request

```sh
curl -X POST "https://edge.adobedc.net/ee/v2/collect?datastreamId={DATASTREAM_ID}"
-H "Content-Type: application/json" 
-d '{
   "events": [
      {
         "xdm": {
            "identityMap": {
               "FPID": [
                  {
                     "id": "79bf8e83-f708-414b-b1ed-5789ff33bf0b",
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
      },
      {
         "xdm": {
            "identityMap": {
               "FPID": [
                  {
                     "id": "871e8460-a329-4e96-a5b6-ff359fb0afb9",
                     "primary": true
                  }
               ]
            },
            "eventType": "web.webinteraction.linkClicks",
            "web": {
               "webInteraction": {
                  "linkClicks": {
                     "value": 1
                  }
               },
               "name": "My Custom Link",
               "URL": "https://example.com"
            },
            "timestamp": "YYYY-08-09T14:09:20.859Z"
         }
      }
   ]
}'
```

#### Authenticated request

```sh
curl -X POST "https://server.adobedc.net/ee/v2/collect?datastreamId={DATASTREAM_ID}" 
-H "Authorization: Bearer {TOKEN}" 
-H "x-gw-ims-org-id: {ORG_ID}" 
-H "x-api-key: {API_KEY}" 
-H "Content-Type: application/json" 
-d '{
   "events": [
      {
         "xdm": {
            "identityMap": {
               "FPID": [
                  {
                     "id": "79bf8e83-f708-414b-b1ed-5789ff33bf0b",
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
      },
      {
         "xdm": {
            "identityMap": {
               "FPID": [
                  {
                     "id": "871e8460-a329-4e96-a5b6-ff359fb0afb9",
                     "primary": true
                  }
               ]
            },
            "eventType": "web.webinteraction.linkClicks",
            "web": {
               "webInteraction": {
                  "linkClicks": {
                     "value": 1
                  }
               },
               "name": "My Custom Link",
               "URL": "https://example.com"
            },
            "timestamp": "YYYY-08-09T14:09:20.859Z"
         }
      }
   ]
}'
```

#### Response

```json
{
  "requestId": "f567a988-4b3c-45a6-9ed8-f283188a445e"
}
```

The following query string parameters are available for this endpoint:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `datastreamId` | `String` | Yes | The ID of the datastream used by the data collection endpoint. |
| `requestId` | `String` | No | Provide an external request tracing ID. The Edge Network always appends an entropy suffix, so the `requestId` in the response always differs from the supplied value (format: `<requestId>-<entropy>`). If none is provided, the Edge Network generates a UUID and appends the entropy suffix. Match on the prefix of the returned value when correlating requests to responses. |
| `silent` | `Boolean` | No | Optional boolean parameter indicating whether the Edge Network should return a `204 No Content` response with an empty payload or not. Critical errors are reported using the corresponding HTTP status code and payload. |

A successful response returns one of the following statuses, and a `requestID` if none was provided in the requst.

* `202 Accepted` when the request was successfully processed
* `204 No Content` when the request was successfully processed and the `silent` parameter was set to `true`
* `400 Bad Request` when the request was not properly formed (e.g., the mandatory primary identity was not found)

If the events you send through this endpoint belong to a session that also calls [`interact`](../interact/index.md), reuse the location hint returned by that endpoint in the `collect` URL path so that the batch is processed on the same edge server. See [Location hints](../../getting-started/location-hints.md) for details.

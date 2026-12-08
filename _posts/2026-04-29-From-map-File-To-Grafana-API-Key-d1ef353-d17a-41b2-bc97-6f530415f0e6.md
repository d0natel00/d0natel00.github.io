---
title: "Map File Leaded Me To Editor's Grafana API Key With a Plot Twist, I Think It's Admin ?"
date: 2026-04-29 00:00:00 +0000
categories: [Web, Information Disclosure]
tags: [Grafana]
image:
  path: ../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/thumb.jpg
  alt: InfoDisclosureImage
---

Hello Friend, Today I’m Going To Explain How I found Grafana ADMIN NAMED (You Will Get the Story) Used Automation API Key (Editor Only) That Exposed Everything Can View/Edit Some Stuff About the Company. Logs, Infrastructure(Databases, Proxies, Origin IPs, System Status, etc ..)

#### What is Grafana ?

**It's An Open Source Analytics Web UI Visualization App Widely used**. You Can Query, Alert, Visualize, Explore Logs, Trace, …  It Connects To Databases To Have a Live Time Visualize !

### API Key Roles :

1.  Viewer-Only (Read Only Access To All Stuff Except Users)
2.  Editor (ViewOnly + Create/Edit Dashboards and Some Other Stuff But Not Users)
3.  Admin (All Stuff, Create/Edit Users, Dashboards, …)

View-Here: [https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/](https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/)

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/views1.png)

**Even, The Least Role Which is Viewer Only Leaked Severity is High !**

CVSS 3.0 (Viewer) :

```
AV:N  
AC:L  
PR:N  
UI:N  
S:U  
C:H  
I:N  
A:N
```

Score: **7.5 (High)**

CVSS 3.0 (Editor) :

```
AV:N  
AC:L  
PR:N  
UI:N  
S:U  
C:H  
I:L  
A:N
```

Score: **8.2 (High) \[At Least\]**

CVSS 3.0 (Admin) :

```
AV:N  
AC:L  
PR:N  
UI:N  
S:U  
C:H  
I:H  
A:H
```

Score: **9.8 (Critical)**

#### Why .map Files ?

Those JSON Files Are Used By Developers For Debugging, Instead of a Big Obfuscated JS File That No One Can Understand When They Are Developing the APP in The DevTools (Developing and Debugging Purposes)

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/aisummary.png)
*AI Summary*

#### How I Found the API Key ?

I Found The Key in Just 10 Minutes, I Was Clicking Everything Inspecting the FrontEnd SourceCode JavaScript Files :

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/jsfile.png)
*FrontEnd SourceCode*

**Clicking That Js File Path, I found It Was Obfuscated But It has a .map File**

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/sourcemapping.png)
*Map File Exists*

and Then Navigated To that Map File, Clicked `CTRL + F` and **Hit Common Words** Like :

token =  
apiKey =  
Authorization  
Bearer  
key =  

and Found a _**1 Match**_ to `apiKey =`

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/apiMapFile.png)
*API KEY Match Found*

the Api Key is Base64 Encoded and a url , So When I Went To Decode it I Found That

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/b64decoded.png)
*ADMIN ??!*

**I Found the admin Word and the Adrenaline Rush Blowed My Brain . I Though That `<redacted>-admin` That I Have the Admin Api Key !**

Nav Url `automation.<redacted>.com (Grafana Web UI)`

**Without** the **Authorization Header With the** `**Bearer (Api Key)**` :

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/unauth.png)
*Unauthorized*

#### **Checking Validation** :

> **\[!\]** Tip: In This Sensitive Situation Don’t Ever Exfiltrate Data From the Company That’s is a Dangerous Violations To the Guidelines . Just Query Metadata and Prove Your Point .

I Requested a GET Request To https://`automation.<redacted>.com/api/datasources`

and It **Responded** !! (**VALID**)

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/responded.png)

From That Situation **I Forgot to Query** `https://automation.<redacted>.com/api/user` **To Check The Api Key Permissions, And Reported the Thing Relying on ADMIN Word and the Decoded Key.**

#### Adrenaline Rush

After Reporting, Waiting Some time (~Week) For the First Response. I Just Used the Key Again to Nudge the Triage That is Dangerous. and Requested To the Endpoint `/api/user`

## Mistake I Realized after Reporting :

**And I Found That Ridiculous Thing That Made it From Critical → High**

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/false.png)
_**Not a GrafanaAdmin**_

```json
{  
  "id": 0,  
  "uid": "<redacted>",  
  "email": "<redacted>-admin",  
  "name": "<redacted>-admin",  
  "login": "<redacted>-admin",  
  "theme": "",  
  "orgId": 1,  
  "isGrafanaAdmin": false,  
  "isDisabled": false,  
  "isExternal": false,  
  "isExternallySynced": false,  
  "isGrafanaAdminExternallySynced": false,  
  "authLabels": null,  
  "updatedAt": "0001-01-01T00:00:00Z",  
  "createdAt": "0001-01-01T00:00:00Z",  
  "avatarUrl": ""  
}
```

## Permissions : (Editor)

```bash
curl -s -X GET -H 'Authorization: Bearer <redacted>' https://automation.<redacted>.com/api/access-control/user/permissions | jq ; echo
```

```json
{  
  "alert.instances.external:read": [  
    "datasources:*"  
  ],  
  "alert.instances:read": [  
    ""  
  ],  
  "alert.notifications.external:read": [  
    "datasources:*"  
  ],  
  "alert.notifications.receivers:list": [  
    ""  
  ],  
  "alert.notifications.receivers:read": [  
    ""  
  ],  
  "alert.notifications.time-intervals:read": [  
    ""  
  ],  
  "alert.notifications:read": [  
    ""  
  ],  
  "alert.rules.external:read": [  
    "datasources:*"  
  ],  
  "alert.rules:read": [  
    "folders:*",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>"  
  ],  
  "alert.silences:read": [  
    "folders:*",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>"  
  ],  
  "annotations:create": [  
    "annotations:type:dashboard"  
  ],  
  "annotations:delete": [  
    "annotations:type:dashboard"  
  ],  
  "annotations:read": [  
    "dashboards:<redacted-uid>-targetGroup",  
    "folders:<redacted-uid>",  
    "dashboards:<redacted-uid>",  
    "annotations:*",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "dashboards:<redacted-uid>",  
    "dashboards:<redacted-uid>"  
  ],  
  "annotations:write": [  
    "annotations:type:dashboard"  
  ],  
  "dashboards:read": [  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "dashboards:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "dashboards:<redacted-uid>",  
    "dashboards:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "dashboards:<redacted-uid>-targetGroup",  
    "folders:<redacted-uid>"  
  ],  
  "datasources.id:read": [  
    "datasources:*"  
  ],  
  "datasources:query": [  
    "datasources:<redacted-uid>",
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:*",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>"  
  ],  
  "datasources:read": [  
    "datasources:*",  
    "datasources:<redacted-uid>",
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>",  
    "datasources:<redacted-uid>"  
  ],  
  "folders:read": [  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>hme",  
    "folders:<redacted-uid>",
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>"  
  ],  
  "library.panels:read": [  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>",  
    "folders:<redacted-uid>"  
  ],  
  "orgs.quotas:read": [  
    ""  
  ],  
  "orgs:read": [  
    ""  
  ],  
  "plugins.app:access": [  
    "plugins:*"  
  ]  
}
```

and the Triager Changed the Severity Because of That .

I Didn’t Get Mad Because It’s My Fault That I didn’t Check First. and Second It’s a VDP By the Way I’m Doing This For Fun. But I Learned From It !

![](../assets/img/d1ef353-d17a-41b2-bc97-6f530415f0e6/resolved.png)
_**Resolved (Closed)**_

#### What I Learned ?

*   **\[Most-Important\] Don’t Submit Reports When You Have an Adrenaline Rush, Wait a Second Let Your Brain Complete the Validation Process. And Evaluate the Exact Impact To Avoid Downgrading the Report Severity**
*   **Analyze Every .map File**

I Hope You Took Any Useful Ideas From This Short Write-up !

Goodbye .
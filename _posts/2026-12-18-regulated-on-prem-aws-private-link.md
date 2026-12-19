---
title: "Private AWS Links Are Not On-Prem"
date: 2026-12-18T00:00:00-04:00
author: Dewan Ahmed
excerpt: "Keeping packets off the public internet solves a routing problem. It doesn't make AWS part of your on-prem audit boundary."
header:
  teaser: "/assets/images/2026/regulated-on-prem-boundary.png"
  og_image: "/assets/images/2026/regulated-on-prem-boundary.png"
  og_image_alt: "A private network path connects a physical datacenter to AWS, but it still crosses a compliance and audit boundary."
tags:
  - architecture
  - security
  - cloud
  - aws
---

Engineers hear "private AWS link" (Direct Connect, VPN, or PrivateLink) and make a familiar leap: if packets stay off the public internet, AWS must be "inside the network." A regulated CISO asks a different question: whose controls apply on the other end? **Private transport is not a private trust boundary.** Even over a private wire, AWS is still a third party with its own hardware, control plane, and audit scope.

If you're a Forward Deployed Engineer (FDE), this post shows you how a regulated CISO draws that boundary and how to answer in architecture review: keep regulated workloads physically on-prem by default, and treat any private AWS route as a documented exception that needs explicit CISO approval.

![Animated architectural diagram contrasting the engineer's private-network mental model against the CISO's compliance and audit boundary](/assets/images/2026/regulated-on-prem-boundary.gif)

## What the AWS link actually buys you

"Private" gets used for three different things in these conversations:

- **AWS Direct Connect** gives you a private physical path into AWS, through a dedicated connection or a partner's hosted connection. Traffic on that path stays off the public internet. That doesn't mean the traffic is encrypted by default.
- **AWS Site-to-Site VPN** gives you an encrypted IPsec tunnel. It commonly runs over the public internet. A private IP VPN over a Direct Connect transit virtual interface can keep the tunnel off the public internet, but that's a property of how you route it, not of the word "VPN."
- **AWS PrivateLink** gives you private access to a service through an endpoint without needing a public IP on the client or the service path. From on-prem, you still need connectivity into the VPC to reach that endpoint, such as Direct Connect or Site-to-Site VPN. PrivateLink doesn't supply that transport.

These are useful controls. None of them turns an AWS VPC into a room in your datacenter.

## Two people, two different questions

The engineer asks, "Where do the packets go?" The CISO asks, "Whose environment are we putting this workload in, and what can we prove about it?" You need both answers; the first isn't evidence for the second.

| What the engineer checks | What the CISO still has to check |
| --- | --- |
| **Packet path:** Does the traffic ever hit the public internet? | **Legal and audit scope:** Does this route introduce a third-party provider or subprocessor? Do its contracts and audit reports cover the service and data in question? |
| **Reachability:** Is the destination on a private address? | **Physical boundary:** Whose facilities and hardware handle the data? |
| **Access:** Can we restrict which clients use the path? | **Control plane and shared responsibility:** Which IAM and service controls do we configure, which does AWS operate, and who can produce evidence for each? |

Say a reporting job in the datacenter sends a customer extract to a service in a VPC over Direct Connect. You can prove that no packet touched the public internet. You still have to figure out whether the service writes the extract to a queue, whether logs retain customer identifiers, and which team can prove when those copies are deleted. The route hasn't changed. The audit scope has.

That's why a CISO can reject the design without disputing a single thing on the network diagram. An AWS audit report may help answer the questions about AWS's controls. It doesn't show that *your* workload, data, and use of those controls are approved.

## Draw the boundary before you draw the route

If the requirement says **regulated on-prem**, treat it as **strictly physical on-prem** by default. Setting that boundary up front keeps teams from building an AWS-dependent integration only to find out in final security review that it can't ship. Keep the regulated workload and its data in the approved datacenter scope. Don't add a private AWS path because a route exists, because it uses private IPs, or because the payload is only logs or backups. Check what those payloads contain before treating them as out of scope.

If you need the AWS route, draw it as an exception across the boundary. Document what can cross, which AWS service and account may receive it, who owns the controls and audit evidence, and when the exception will be reviewed. Get explicit CISO approval before enabling the route. Approval for that flow doesn't move the wall; it authorizes one crossing.

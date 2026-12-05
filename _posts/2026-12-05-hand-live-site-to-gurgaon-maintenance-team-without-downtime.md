---
layout: post
title: "How to hand a live site to a Gurgaon maintenance team without downtime"
author: Lokendra Singh, Founder at Aukark
date: 2026-12-05 10:00:00 +0530
description: "A step-by-step handover sequence for Gurgaon businesses moving a live website to a new maintenance team: inventory, backups, parallel access, audit, staging and clean-up."
---

By Lokendra Singh, Founder at Aukark

Switching the people who look after your website should be invisible to your customers. Enquiry forms keep working, pages keep loading, and nobody outside your office notices a change. In practice, handovers go wrong in small, avoidable ways: an expired password, a DNS record nobody documented, a contact form that quietly sends leads to a former freelancer's inbox.

This is the sequence I recommend to Gurgaon businesses moving their live site to a new maintenance team, whether that is a new agency, a freelancer or an in-house person. The aim is simple: no downtime and no lost enquiries.

## Step 1: Take stock before anyone touches anything

Start with a written inventory. You cannot hand over what you have not listed.

- Domain: registrar, account owner, renewal date, who has the login.
- DNS: where it is managed (registrar, hosting panel or a service like Cloudflare), and a screenshot or export of every record.
- Hosting: provider, plan, control panel login, server location.
- Website platform: WordPress admin, theme, plugins and any paid licences.
- Email: where business email is hosted, and whether the website sends mail through it.
- Integrations: forms, CRM, WhatsApp, payment gateways, analytics, Search Console, Tag Manager.

If any of these accounts are in the outgoing person's name, fix that first. Ask for ownership to be transferred to your business, not just a shared password.

## Step 2: Make full backups you control

Before the new team makes a single change, take a complete backup of files and database, and store a copy somewhere your business controls. Ask the outgoing team for their most recent backup too. Two independent backups give you a way back if anything unexpected happens.

## Step 3: Give the new team access in parallel

The safest handover overlaps. Add the new team as users on hosting, WordPress and analytics while the old team still has access. Do not remove anyone yet. This is also the moment to rotate shared passwords so that every person has their own login, which makes later clean-up much easier.

## Step 4: Let the new team audit before they change

A good maintenance team will want to look first and act second. A sensible first audit covers:

- WordPress, theme and plugin versions, and which updates are pending
- abandoned or duplicate plugins
- PHP version and hosting health
- backup schedule and where backups go
- SSL certificate status and renewal
- form delivery: where every form actually sends its emails
- uptime and speed baseline

Ask for the audit in writing. It becomes the starting point for their work and a record of what they inherited.

## Step 5: Test updates on staging, not on the live site

If the site needs a batch of updates, they should be applied on a staging copy first, checked, and only then applied to the live site. If your hosting does not offer staging, the team can create one. This is the single biggest protection against downtime during a handover.

## Step 6: Move anything that has to move, carefully

Sometimes the handover also means moving hosting. If so:

- lower the DNS TTL in advance so changes spread faster
- copy the site to the new host and test it using a temporary URL or hosts-file override
- check forms, email sending, SSL and redirects on the new server
- switch DNS at a quiet hour for your business, and keep the old hosting active until the new setup is confirmed

Never cancel old hosting on the same day you switch.

## Step 7: Confirm, then close the old access

Once the new team has run the site through a normal cycle of updates and backups, remove the outgoing team's access, close any accounts that are no longer needed, and update your ownership sheet. Send a polite written note to the outgoing team confirming the handover is complete.

## A one-page handover record

Keep a single document listing every account, who owns it, who has access and when it was last checked. Update it on the day of handover and every time something changes.

At [Aukark](https://aukark.com) we receive sites this way, and we describe what ongoing care looks like on [Aukark's maintenance page](https://aukark.com/website-maintenance-services-gurgaon). The steps above work whoever you hand your site to. If you want to go through your inventory with someone, you can find [the Gurugram HQ on Google Maps](https://www.google.com/maps?cid=7290571004573913677) in DLF Phase 2.

A handover done this way is quiet, documented and reversible. That is exactly how it should feel.

Aukark  
Ground Floor, 10, Poorvi Marg, DLF Phase 2, Sector 25, Gurugram, Haryana 122002  
aukark.com  
+91 94522 09150

# HMB

HMB (hold my beer - I'm a handyman) is an app designed for a single handyman to run their business.

HMB supports the following:
* customer database
* supplier database
* job management
* timekeeping
* shopping list
* global shopping list
* job invoicing

## Features

HMB supports the following features:
* customer database including multiple contacts and sites.
* supplier database
* job management
* attach photos to Jobs.
* time keeping
* globally shopping list built from job/task based checklists.
* basic job invoicing (partially working)
* quoting (partially working)
* click to dial 
* click to email
* click to text (coming)

# Overview

HMB is based around Jobs. 
A Job represents work for a customer at a specific site.

Within a Job you create the set of Tasks that make up the parts of a Job.
Time tracking and costings are done against a task.

Each Task can have a checklist associated with it. Items in the checklist that
are marked as 'need to be purchased' will be added to the global shopping list
and will appear on the Job invoice.

The global shopping list is a list of all items that need to be purchased.

## invoicing
You can either progressively invoice for work done or wait until the task/job is complete.

Invoicing is very basic and you still need an external accounting package.

Currently HMB supports Xero and is able to upload an invoice directly into Xero (WIP).

# Getting started
When you first launch HMB the 'Setup Wizard' will automatically launch.

If you are uncertain about any field just leave it blank for now but fill in as much business information as you can.

You can re-run the Setup Wizard at any time from the System | Setup Wizard menu, or you can edit individual elements by accessing the various pages under the System menu such as 'Business', 'Billing' etc.

## Jobs
HMB is Job centric and creating your first Job is the the right place to start.

Note: it's important to read up on the section about backups.


## limitations
HMB can only run on a single device - for most people this will mean your phone.
The advantage is that HMB works even when you don't have a mobile connection, the disadvantage is that if you lose
or damage your phone you have just lost all your customer and job data and there is no way to share your HMB data with another team member.

So - you need to **backup** HMB on a regular basis - it's easy and only takes a moment - see the section below on backups.










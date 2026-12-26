---
title: "Migrating from and to Medusa"
description: "I migrate stores to Medusa, migrate them away from it, and look after Medusa stores day to day as both admin and developer."
date: 2026-12-21
tag_label: Medusa · Services
---
<p>Medusa is an open-source commerce platform you can host yourself and change at the code level. That freedom suits some stores very well, and it also means more of the work sits with you: data, hosting, updates and custom code. I offer three services around it: moving a store to Medusa, moving a store away from Medusa, and running a Medusa store for you as admin and developer.</p>

<h2>1. Migrating to Medusa</h2>
<p>A move to Medusa is more than a data import. You are moving your catalog and customers, and rebuilding the behavior your store relies on. Here is how a typical Shopify store maps across:</p>
<div class="tw"><table>
  <thead><tr><th>From Shopify</th><th>In Medusa</th><th>Effort</th></tr></thead>
  <tbody>
    <tr><td>Products, variants, options, images</td><td>Product module</td><td>Migrate</td></tr>
    <tr><td>Collections and tags</td><td>Collections, categories and tags</td><td>Migrate and map</td></tr>
    <tr><td>Inventory and locations</td><td>Inventory and stock location modules</td><td>Migrate and reconcile</td></tr>
    <tr><td>Metafields</td><td>Metadata, or a custom data model</td><td>Decide field by field</td></tr>
    <tr><td>Customers and addresses</td><td>Customer module</td><td>Migrate, passwords reset</td></tr>
    <tr><td>Order history</td><td>Needs custom code</td><td>Plan separately</td></tr>
    <tr><td>Theme and Liquid</td><td>A new storefront, for example Next.js</td><td>Rebuild</td></tr>
    <tr><td>Apps and Shopify Functions</td><td>Modules, workflows and integrations</td><td>Rebuild or replace</td></tr>
  </tbody>
</table></div>
<p>What I do:</p>
<ul>
  <li><b>Audit first.</b> I list every app, custom rule and integration, and we decide what to rebuild, replace or drop.</li>
  <li><b>Extract, transform, load.</b> The three stages stay separate, so a mapping can be fixed and the import run again without starting over.</li>
  <li><b>Repeatable imports.</b> The original Shopify ID is stored on each record, so a second run updates items instead of duplicating them.</li>
  <li><b>Dry run and reconcile.</b> I test with a small batch, then compare counts, prices and stock against the source store.</li>
  <li><b>Protect SEO.</b> Old URLs are mapped to new ones and redirects are set up before the domain is switched.</li>
  <li><b>Custom behavior.</b> What your apps and Functions did is rebuilt as Medusa modules, workflows, API routes and subscribers inside your own project.</li>
</ul>

<h2>2. Migrating away from Medusa</h2>
<p>Sometimes a store outgrows the effort of running its own platform, or the team would rather not carry hosting, updates and security any more. In that case I can move it to Shopify, or to another platform you choose.</p>
<div class="tw"><table>
  <thead><tr><th>In Medusa</th><th>In Shopify</th><th>Effort</th></tr></thead>
  <tbody>
    <tr><td>Products, variants, options, images</td><td>Products and variants</td><td>Export, map and import</td></tr>
    <tr><td>Collections, categories and tags</td><td>Collections and tags</td><td>Map</td></tr>
    <tr><td>Inventory and stock locations</td><td>Inventory and locations</td><td>Reconcile</td></tr>
    <tr><td>Metadata and custom data models</td><td>Metafields and metaobjects</td><td>Decide field by field</td></tr>
    <tr><td>Customers and addresses</td><td>Customers</td><td>Migrate, customers set a new password</td></tr>
    <tr><td>Order history</td><td>Imported orders</td><td>Plan separately</td></tr>
    <tr><td>Custom storefront</td><td>A theme, or a headless storefront</td><td>Rebuild</td></tr>
    <tr><td>Modules and workflows</td><td>Apps, Functions and Flow</td><td>Rebuild or replace</td></tr>
  </tbody>
</table></div>
<p>The approach is the same as above: audit, a repeatable import, a dry run with reconciliation, and redirects from every old URL, so your search rankings and existing links keep working.</p>

<h2>3. Running your Medusa store</h2>
<p>If you already have a Medusa store, or just moved to one, I can look after it for you in two roles.</p>
<h3>As admin</h3>
<ul>
  <li>Products, prices, inventory and collections</li>
  <li>Orders, returns and refunds</li>
  <li>Promotions, regions, shipping options and tax settings</li>
  <li>Users, roles and access to the dashboard</li>
</ul>
<h3>As developer</h3>
<ul>
  <li><b>Custom modules and module links</b> for your own data, such as brands, warranties or B2B price agreements.</li>
  <li><b>Workflows</b> for multi-step processes, with compensation steps that undo work when something fails.</li>
  <li><b>API routes, subscribers and scheduled jobs</b> for integrations such as an ERP or fulfillment sync.</li>
  <li><b>Admin widgets and UI routes</b> that add panels and whole pages to the dashboard.</li>
  <li><b>Storefront work</b>, payment, shipping and tax provider setup.</li>
  <li><b>Upgrades, deployment and fixes</b> to keep the project current and running.</li>
</ul>
<p>You decide how much of this you want. Some owners only need the admin side covered, some only need a developer when something has to be built, and some want both.</p>

<h2>Is Medusa the right choice?</h2>
<p>Medusa fits when your business rules keep running into platform limits, or when you want to own the code and the data. The trade-off is that hosting, updates and security become your responsibility, or mine if you hand them to me. If your store is mostly standard and runs well today, staying where you are is often the better choice, and I will tell you so.</p>

<h2>Where to start</h2>
<p>Tell me where your store is today and where you want it to be: moving to Medusa, moving away from it, or simply needing someone to look after it. I will reply with what moves, what has to be rebuilt and what I would leave behind.</p>

<a class="btn primary" href="#cform"><span>Discuss your Medusa project →</span></a>

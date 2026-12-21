---
title: "Moving to Medusa.js: Migrating Your Store and Building Custom Extensions"
description: "What moves in a Shopify to Medusa migration, what has to be rebuilt, and how custom extensions work in Medusa v2."
date: 2026-12-21
tag_label: Medusa · Migration
---
<p>Medusa is an open-source commerce platform you can host yourself and change at the code level. That freedom is the reason to move to it, and it also makes a migration more than a data import. You are moving your catalog and customers, and rebuilding the behavior your store relies on.</p>

<h2>What moves, and what has to be rebuilt</h2>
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

<h2>How a safe migration works</h2>
<ul>
  <li><b>Audit first.</b> List every app, custom rule and integration, and decide what to rebuild, replace or drop.</li>
  <li><b>Extract, transform, load.</b> Keep the three stages separate, so you can fix a mapping and run it again without starting over.</li>
  <li><b>Make it repeatable.</b> Store the original Shopify ID on each record, so a second run updates items instead of duplicating them.</li>
  <li><b>Dry run and reconcile.</b> Test with a small batch, then compare counts, prices and stock against the source store.</li>
  <li><b>Protect SEO.</b> Map old URLs to new ones and set up redirects in the storefront before you switch the domain.</li>
</ul>
<p>Medusa also offers a <a href="https://medusajs.com/blog/migrate-shopify-medusa" target="_blank" rel="noopener">migration tool in its MCP server</a> for products, inventory and collections, which requires a Medusa Cloud organization. Orders, customers and store-specific logic still need their own plan.</p>

<h2>Custom extensions: where Medusa differs</h2>
<p>In Shopify, custom behavior usually lives in an app or a Function that talks to the platform from outside. In Medusa it lives inside your own project:</p>
<ul>
  <li><b>Modules</b> hold your own data and logic, such as brands, warranties or B2B price agreements.</li>
  <li><b>Module links</b> connect that data to products, customers or orders without changing the core.</li>
  <li><b>Workflows</b> run multi-step processes, with compensation steps that undo work when something fails. Hooks let you add logic to existing workflows.</li>
  <li><b>API routes</b> expose endpoints to your storefront, admin or third-party services.</li>
  <li><b>Subscribers and scheduled jobs</b> react to events or run on a timer.</li>
  <li><b>Admin widgets and UI routes</b> add panels and whole pages to the dashboard.</li>
  <li><b>Plugins</b> package these pieces so you can reuse them across projects.</li>
</ul>

<h2>A small example</h2>
<p>A subscriber is a single file in <code>src/subscribers</code>. This one runs whenever an order is placed, and is a natural starting point for an ERP or fulfillment sync:</p>

```ts
import type { SubscriberArgs, SubscriberConfig } from "@medusajs/framework"

export default async function orderPlacedHandler({
  event: { data },
  container,
}: SubscriberArgs<{ id: string }>) {
  const logger = container.resolve("logger")
  logger.info(`Order placed: ${data.id}`)
}

export const config: SubscriberConfig = {
  event: "order.placed",
}
```

<h2>Is Medusa the right move?</h2>
<p>It fits when your business rules keep running into platform limits, or when you want to own the code and the data. The trade-off is that hosting, updates and security become your responsibility. If your store is mostly standard and runs well today, staying put is often the better choice.</p>
<p>If you are weighing a move, tell me what your store does today. I can help you list what migrates, what needs a custom extension and what to leave behind.</p>

<a class="btn primary" href="#cform"><span>Discuss your migration →</span></a>

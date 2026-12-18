# Storelink

[Storelink](https://store.link) turns a Google Sheet into an online store. Use the plugin in Claude, ChatGPT or Codex to publish your store, manage orders and see what’s selling.

## Use it

[Connect your account](#connect-your-account). If you run several stores, name the one you want to work on.

- **“What sold this week?”** See sales and top products without changing anything.
- **“Create a store for my handmade candles.”** Choose a name, currency and where orders go. Grant Google Sheets access if prompted. Storelink publishes the store with sample products if you skip adding your own.
- **“Mark order 10452 as shipped with this tracking number.”** The assistant checks the order and asks you to confirm before Storelink emails the customer.

## What the server tools can do

Your Storelink role and plan determine which tools you can use. **Changes can go live immediately.**

- **Publish and edit.** Publish a store, upload images, add or hide products, change prices and stock, sync categories from Google Sheets, create coupons and publish or unpublish pages. Edit the design, menus, SEO, language, currency, checkout and shipping.
- **Send emails and manage orders.** Creating an order from an approved draft deducts stock and emails receipts to the store and customer when addresses are available. Status changes send email to customers who provided an address. Notes stay internal unless you choose to send them. Cancelling an order can restock items.
- **Delete.** Permanently delete coupons or pages. Deleting a page also removes its menu links. Replacing a list can delete omitted product variants, page sections, menu items, checkout fields, shipping methods, custom code or webhooks. Changing Product Sheet settings can rebuild the catalog and rewrite sheet data.
- **Change access.** Email or resend team invitations, cancel invites, change roles or revoke a member’s access immediately. Open, close or password-protect the store. Changing its domain can break existing links.
- **Configure integrations.** Change order destinations, enable tracking, set up webhooks and run custom code on the live storefront.

**Payment settings are read-only.** The tools record manual orders as cash. They can’t charge customers, issue refunds or transfer money. Use the [dashboard](https://dashboard.store.link) for payments, billing and deleting or transferring a store. Delete whole products in the Product Sheet.

## Data

The plugin includes a skill and connects to Storelink’s remote MCP server at `https://dashboard.store.link/mcp`. It runs no local server and stores no data of its own.

- **Tool calls.** Your app sends Storelink the store ID, searches and details needed for your request. Inputs and results can include products, orders, customer names, emails, phone numbers, addresses, notes, sales, team members, page content and settings.
- **Store setup.** Storelink uses OpenAI to generate designs, images and sample products from what you sell. It reads and writes products, stock and orders in your connected Google Sheets.
- **Images and reports.** The assistant can run an upload command to send an image you select to Storelink’s Amazon S3 storage using a temporary URL. The resulting image is public. Supported apps load interactive views from Storelink and images from `cdn.store.link`, `proxy.store.link` or `lh3.googleusercontent.com`.
- **Order recipients.** You can route orders to email or Google Sheets and let shoppers send orders via WhatsApp. Webhooks can send order and customer details to URLs you choose when orders are placed or updated.
- **Visitor activity.** Google Analytics and Meta Pixel can send activity to Google and Meta when enabled. Custom code runs in shoppers’ browsers and can send data to other services.

## Connect your account

### Claude and Cowork

In [your plugins](https://claude.ai/customize/plugins/yours), choose **Add → Add marketplace** and enter `https://github.com/microdotcompany/storelink-agent-plugin`. Install Storelink, open it and sign in under **Connectors**. A team owner may need to add the connector first.

### Claude Code

```text
/plugin marketplace add microdotcompany/storelink-agent-plugin
/plugin install storelink@storelink
```

Run `/mcp`, choose **storelink** and sign in.

### ChatGPT

Connect Storelink from the app directory or use the [custom connector](#connector-only). Sign in with your Storelink account.

### Codex

```sh
codex plugin marketplace add microdotcompany/storelink-agent-plugin
codex plugin add storelink@storelink
codex mcp list
```

If `storelink` is missing from the list, run the Codex setup below. Otherwise, run `codex mcp login storelink`.

### Connector only

To use the tools without the skill, add `https://dashboard.store.link/mcp` as a custom connector and sign in.

**Claude Code** — sign in through `/mcp` after adding the server.

```sh
claude mcp add --transport http storelink https://dashboard.store.link/mcp
```

**Codex**

```sh
codex mcp add storelink --url https://dashboard.store.link/mcp
codex mcp login storelink
```

## Disconnect

Open [AI agents](https://dashboard.store.link/ai-agents) in the Storelink dashboard and select **Disconnect** next to the app.

## Support

[Storelink Help](https://store.link/help/) · [Contact us](https://store.link/help/contact) · [Privacy](https://store.link/privacy) · [Terms](https://store.link/terms)

## License

[MIT](LICENSE)

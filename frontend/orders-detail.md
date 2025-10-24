# Order Detail (`/orders/:orderId`)

## Purpose
- Surface complete order context (status, totals, shipping, deposits) so ops staff can reconcile and act without leaving the page.
- Provide inline controls for recording payments/refunds and refreshing the payment ledger.

## Data & Dependencies
- Loads order detail and line items via `ordersService.get(orderId, token)`; responses include payment summary, deposit ledger, and shipping metadata.
- Records payments/refunds through `ordersService.recordPayment(orderId, payload, token)` and refreshes the ledger via `ordersService.getPayments` when requested.
- Reuses locale-based currency formatting from client settings (`currencySymbol` from the order payload).

## Key Interactions
- Header breadcrumbs and the Documents menu provide full-screen previews for invoices, delivery notes, and keg labels; each opens an iframe (currently pointing to indiebrewer.com) with Print, Send (email/WhatsApp), and Download controls while the underlying PDF generation remains stubbed.
- Summary cards show client info, dispatch state, payments, and deposit balances with status chips indicating due/paid/refunded flags.
- Items card lists every line (including multipacks, services, and single containers) with unit prices and totals; “Add item” opens the beer picker dialog which now surfaces in-stock multipacks and single containers, pre-filling the line form while allowing operators to override quantity, pricing, and tax where required.
- Items card lists every line (including multipacks, services, and single containers) with unit prices and totals; “Add item” opens the beer picker dialog which now surfaces in-stock multipacks and single containers, pre-filling the line form while allowing operators to override quantity, pricing, tax, and the free-text unit label (tooltips explain that the label feeds invoices/delivery paperwork).
- Line item defaults honour the client’s assigned pricebook—multipack overrides and single-container prices use the matching pricebook entry when present, falling back to manual entry only when no price is defined.
- Editing line items is limited to orders in the Draft state; confirmed orders prompt a confirmation dialog before allowing add/edit/remove operations.
- Payment ledger table lists chronological entries with method, reference, signed amount, and running balance; “Refresh” re-pulls the ledger without reloading the page.
- “Add payment” opens the payment dialog (amount, kind, method, reference, deposit credit) and displays snackbars on success/failure.

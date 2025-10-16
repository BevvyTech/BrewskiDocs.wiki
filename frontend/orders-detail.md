# Order Detail (`/orders/:orderId`)

## Purpose
- Surface complete order context (status, totals, shipping, deposits) so ops staff can reconcile and act without leaving the page.
- Provide inline controls for recording payments/refunds and refreshing the payment ledger.

## Data & Dependencies
- Loads order detail and line items via `ordersService.get(orderId, token)`; responses include payment summary, deposit ledger, and shipping metadata.
- Records payments/refunds through `ordersService.recordPayment(orderId, payload, token)` and refreshes the ledger via `ordersService.getPayments` when requested.
- Reuses locale-based currency formatting from client settings (`currencySymbol` from the order payload).

## Key Interactions
- Header breadcrumbs and document menu offer quick navigation plus invoice/delivery note entry points (PDF open/download stubs today).
- Summary cards show client info, dispatch state, payments, and deposit balances with status chips indicating due/paid/refunded flags.
- Items card lists every line (including multipacks, services, and single containers) with unit prices and totals; “Add item” opens the beer picker dialog which now surfaces in-stock multipacks and single containers, pre-filling the line form while allowing operators to override quantity, pricing, and tax where required.
- Payment ledger table lists chronological entries with method, reference, signed amount, and running balance; “Refresh” re-pulls the ledger without reloading the page.
- “Add payment” opens the payment dialog (amount, kind, method, reference, deposit credit) and displays snackbars on success/failure.

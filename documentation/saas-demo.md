# SaaS Prototype — Functional Demonstration

The screenshots below were captured during the Odoo SaaS / Studio
prototyping phase, before the native module implementation. They
illustrate the functional workflow, not the native OWL interface
or a test run of the native module on Odoo Community or Enterprise.

## 1. Enable collaborative invoicing

A dedicated action activates collaborative invoicing on a draft
customer invoice. The developer tooltip is visible in this capture
because it was taken during prototyping.

![Enable collaborative invoicing](../screenshots/saas/01-enable-collaborative-invoicing.webp)

## 2. Define contributor allocations

The invoice is allocated among three contributors: EUR 500, EUR 400
and EUR 300, for a total of EUR 1,200.

![Contributor allocation](../screenshots/saas/02-contributor-allocation.webp)

## 3. Validate allocation consistency

In a separate negative scenario, the prototype refuses to post
an invoice when its contributor allocations do not match the invoice total.

![Allocation validation](../screenshots/saas/03-allocation-validation.png)

## 4. Link a payment to a contribution

The contribution record shows an associated EUR 200 payment
against an allocated amount of EUR 500.

![Linked payment](../screenshots/saas/04-linked-payment.png)

## 5. Detect unallocated payments

The invoice shows contributor-specific confirmed amounts and balances,
alongside a separate indicator for payments that have not yet been
assigned to a contributor.

![Unallocated payment detection](../screenshots/saas/05-unallocated-payment.png)

## 6. Select a contributor for manual assignment

The reconciled payment record offers a contributor selection
and an action for assigning that payment. The screenshot shows the
selection stage, not the completed assignment.

![Manual payment assignment](../screenshots/saas/06-manual-assignment.png)

## Scope of the demonstration

The prototype was used to explore the accounting workflow and
validate the functional approach before implementing the native module.
The native module and its validation status are described separately
in the [project overview](../README.md).

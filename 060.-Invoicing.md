HBM allows you to Invoice your Jobs either at the end of a job or as the Job progresses.

HMB has two invoicing levels.

## Simple Invoice
This is the standard invoicing model within HMB.
When you generate an invoice it is held in the HMB system and you can email an PDF copy of the invoice to your customer.
HMB doesn't track your invoice and you would normally need to manually enter the invoice details into your account package.

## Integrated Invoicing.
HMB generates an Invoice as per 'Simple Invoicing' but is able to automatically send the invoice to your Accounting package.
Once HMB has generated an Invoice you can edit the Invoice in your accounting package before sending it your customer.

The following Invoicing packages are supported:
* Xero

NOTE: this is a work in progress.

# Generating an Invoice
You generate an invoice by clicking the 'Invoices' button from the Job card and the clicking 'Create Invoice'.


# Billing Model
HMB supports both Fixed Price and Time and Materials billing.

* Fixed Price - the Job is billed to the customer for a pre-agreed fixed price.
* Time and Materials (T&M) - the Job is billed at an agreed hourly rate plus the cost of materials.

When creating a Job you choose the Billing Model.

When creating Tasks within a Job they inherit the Job's billing model however you can alter the billing model on a per Task basis.

Regardless of the Billing Model the charge calculations are derived from the Tasks that make up a Job.

# Configure Billing
The System screen allows you to set default Hourly rates and Callout rates for Jobs billed as T&M.

You can override the default rates via the Customer Screen and then again at the Job level.

# Time and Material Billing (T&M)
For T&M billing you track you time by creating Time Entries within a Task.
For Materials you add checklist items to the task and mark them as `Materials - buy` or `Tools - buy`.

With T&M billing you can progressively bill the customer by creating an invoice at any time.
Work done and materials marked as completed will be added to the invoice.

Before the invoice is generated you have the opportunity to edit what tasks and materials are included.

When you generate a 'final' invoice all non-invoices time and materials are included. Additionally all Tasks for the associated
Job are marked as complete and billed along with any checklist items.
 

# Fixed Price
The Fixed Price Billing Model allows you to bill progress payments to your customer.
At any point, you can create an Invoice for the job and enter a amount or a % of the quoted amount to generate an invoice.

The system will not let you bill above 100% of the quoted price.

When you generate the final invoice all tasks and task checklist items are marked as complete.


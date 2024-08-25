# Jobs

A Job is used to track work we are doing for a customer.
![image](https://github.com/bsutton/handyman/assets/900408/4e920a47-d1dd-4c98-b2f6-b6311dad7302)


How you use a Job is fairly flexible but generally I recommend creating
a Job each time a customer books a service.  If you are working on a Job and the customer wants to add another task then just add a Task to the existing job.

A job is associated with a single customer and site (simply an address associated
with a customer) and Invoicing is done against a Job.

Within a Job you create Tasks, a Job must have at least one Task, but often has many Tasks.

A task is where we track time and materials used on the job and where we start when doing
job estimates.

As an example you might create a job called:

'Shed and Gates' 

Then within the Job you might have the following tasks
* order shed
* build shed
* order gate latch
* install gate latch

> How you break down the set of tasks is really up to what you find convenient.

Read the section on Tasks for more details.

Once you have a Task you can add a checklist to track items that you need
to take or purchase to complete the task.

Items in you checklist that are marked as 'buy' can be
seen in the shopping list - so next time you go to the hardware store
you can access a single shopping list, mark items as complted and track how much 
you paid for each item.

## Creating a Job
You create a Job by clicking the '+' icon on the Job list screen (top right corner).

Enter a Job name and select a customer from the drop list. If it's a new customer then click the '+'
icon next to the Customer drop list to add a new customer. Whilst adding the customer you should add a contact and site.

Choose the billing type: (THIS IS NOT YET IMPLEMENTED)
* Time and Materials (T&M) - you will bill the customer for your time at an agreed hourly rate plus the cost of any materials.
* Fixed Price (Fixed) - you will be the customer an agreed amount.

Note: when creating a Task it will default to the same billing type as the Job but you can override this on a per Task basis allowing you to used a mixed billing model for the Job (e.g. some Tasks are Fixed , some are T&M).

## Billing Rates
The System screen allows you to enter a default Hourly Rate and a default Callout fee.
When creating a Customer you can set an alternate Hourly Rate or Call out fee which will then be used for Jobs and Tasks associated with that Customer.
When creating a Job you can enter a specific rate for that Job, otherwise it will default to the customer rate or if none, the system rate.


Read up on [Tasks](https://github.com/bsutton/hmb/wiki/Tasks)
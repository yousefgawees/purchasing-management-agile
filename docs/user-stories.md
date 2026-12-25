# User stories, acceptance criteria and test cases

20 stories across 4 epics. Priorities use MoSCoW; estimates use Fibonacci story points.

## US-01: View Department Budget

*Epic: EPIC-01 - Budget Management | Priority: Must Have | Story Points: 2*

**User Story**

As a Headteacher, I want to view the allocated budget for each department, so that I can monitor available funds and control spending.

**Acceptance Criteria**

- The system must display all departments within the institution.
- The system must show the allocated budget for each department.
- The system must display the total amount spent by each department.
- The system must calculate and display the remaining budget.
- The system must show updated budget information after an approved purchase is recorded.

**Test Cases**

- **TC-01:** Verify that all departments are displayed.
  - Expected Result: All registered departments appear.
- **TC-02:** Verify allocated budget display.
  - Expected Result: The correct allocated budget appears for each department.
- **TC-03:** Verify total expenditure.
  - Expected Result: The system displays the correct total spent.
- **TC-04:** Verify remaining budget calculation.
  - Expected Result: Remaining Budget = Allocated Budget - Total Spent.
- **TC-05:** Verify budget update after an approved purchase.
  - Expected Result: The remaining budget is updated correctly.

## US-02: View Remaining Budget

*Epic: EPIC-01 - Budget Management | Priority: Must Have | Story Points: 2*

**User Story**

As a Department Head, I want to view the remaining budget for my department, so that I can plan future purchases without exceeding the allocated budget.

**Acceptance Criteria**

- The system must display the department's allocated budget.
- The system must display the total approved expenditure.
- The system must calculate the remaining budget automatically.
- The remaining budget must equal the allocated budget minus approved expenditure.
- The system must update the remaining budget whenever a new purchase is approved.

**Test Cases**

- **TC-01:** Check that the allocated budget is displayed correctly.
  - Expected Result: The correct allocated budget appears.
- **TC-02:** Check that approved expenditure is displayed.
  - Expected Result: The correct total expenditure appears.
- **TC-03:** Check the remaining budget calculation.
  - Expected Result: The system calculates the correct difference.
- **TC-04:** Check calculation accuracy.
  - Expected Result: Remaining budget = Allocated budget - Approved expenditure.
- **TC-05:** Approve a new purchase.
  - Expected Result: The remaining budget is updated automatically.

## US-03: Submit Department Budget Request

*Epic: EPIC-01 - Budget Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Department Head, I want to submit an itemized annual budget request, so that I can request the funds needed for my department's activities.

**Acceptance Criteria**

- The system must allow the Department Head to create a new budget request.
- The system must allow adding multiple items to the request.
- Each item must include a description and estimated cost.
- The system must calculate the total requested amount automatically.
- The system must allow the Department Head to submit the request for review.
- The system must confirm that the request has been submitted successfully.

**Test Cases**

- **TC-01:** Create a new budget request.
  - Expected Result: A new budget request is created.
- **TC-02:** Add multiple items to the request.
  - Expected Result: All entered items appear in the request.
- **TC-03:** Enter item descriptions and estimated costs.
  - Expected Result: The system saves the entered information correctly.
- **TC-04:** Verify total requested amount.
  - Expected Result: The system calculates the sum of all item costs correctly.
- **TC-05:** Submit a valid budget request.
  - Expected Result: The request is submitted successfully.
- **TC-06:** Submit an empty budget request.
  - Expected Result: The system prevents submission and displays a validation message.
- **TC-07:** Check the confirmation after submitting a valid budget request.
  - Expected Result: The system confirms that the request has been submitted successfully.

## US-04: Review Department Budget Request

*Epic: EPIC-01 - Budget Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Headteacher, I want to review and approve or reject department budget requests, so that I can distribute the available annual budget according to the institution's priorities.

**Acceptance Criteria**

- The system must display all submitted department budget requests.
- The system must allow the Headteacher to view the requested items and their estimated costs.
- The system must display the total requested amount for each department.
- The system must allow the Headteacher to approve or reject a budget request.
- The system must allow the Headteacher to enter comments when rejecting a request.
- The system must update the request status after a decision is made.
- The system must notify the Department Head of the decision.

**Test Cases**

- **TC-01:** View submitted budget requests.
  - Expected Result: All submitted requests are displayed.
- **TC-02:** Open a department budget request.
  - Expected Result: All requested items and estimated costs are displayed correctly.
- **TC-03:** Verify the total requested amount.
  - Expected Result: The system displays the correct sum of all requested items.
- **TC-04:** Approve a budget request.
  - Expected Result: The request status changes to Approved.
- **TC-05:** Reject a budget request with comments.
  - Expected Result: The request status changes to Rejected and the comments are saved.
- **TC-06:** Verify request status update.
  - Expected Result: The latest decision is displayed correctly.
- **TC-07:** Verify notification.
  - Expected Result: The Department Head receives the decision notification.

## US-05: Allocate Department Budget

*Epic: EPIC-01 - Budget Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Headteacher, I want to allocate the approved annual budget to each department, so that available funds are distributed according to the institution's priorities and financial limits.

**Acceptance Criteria**

- The system must display the total annual budget allocated to the institution.
- The system must allow the Headteacher to assign a budget to each department.
- The system must calculate the total amount allocated across all departments.
- The system must prevent allocations that exceed the institution's total annual budget.
- The system must allow the Headteacher to modify department allocations before final confirmation.
- The system must save the approved department budgets.
- The system must display the final allocated budget for each department.

**Test Cases**

- **TC-01:** View the institution's annual budget.
  - Expected Result: The correct total annual budget is displayed.
- **TC-02:** Assign a budget to a department.
  - Expected Result: The assigned budget is saved correctly.
- **TC-03:** Allocate budgets to multiple departments.
  - Expected Result: The system calculates the total allocated amount correctly.
- **TC-04:** Allocate more than the available annual budget.
  - Expected Result: The system prevents the allocation and displays an error message.
- **TC-05:** Modify a department's budget before confirmation.
  - Expected Result: The updated amount is saved correctly.
- **TC-06:** Confirm the final department allocations.
  - Expected Result: All approved department budgets are saved successfully.
- **TC-07:** View final department budgets.
  - Expected Result: The system displays the correct final allocation for each department.

## US-06: Create Purchase Order

*Epic: EPIC-02 - Purchase Order Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Department Head, I want to create a purchase order containing the required products and quantities, so that I can request the items needed by my department.

**Acceptance Criteria**

- The system must allow authorized Department Heads to create a new purchase order.
- The system must allow users to select products from the available product catalogue.
- Each purchase order item must include a product name, quantity, and unit price.
- The system must calculate the total purchase order amount automatically.
- The system must allow users to enter additional notes or requirements.
- The system must assign a unique reference number to each purchase order.
- The system must save the purchase order with a Draft status.
- The system must prevent saving a purchase order without the required information.

**Test Cases**

- **TC-01:** Create a new purchase order.
  - Expected Result: A new purchase order form is displayed.
- **TC-02:** Select products from the catalogue.
  - Expected Result: The selected products are added to the purchase order.
- **TC-03:** Enter product quantities and unit prices.
  - Expected Result: The system saves the entered values correctly.
- **TC-04:** Verify automatic total calculation.
  - Expected Result: The system calculates the total amount correctly based on quantities and unit prices.
- **TC-05:** Enter additional notes.
  - Expected Result: The notes are saved with the purchase order.
- **TC-06:** Verify unique reference number.
  - Expected Result: The system generates a unique reference number.
- **TC-07:** Save the purchase order.
  - Expected Result: The purchase order is saved with Draft status.
- **TC-08:** Save a purchase order with missing required information.
  - Expected Result: The system prevents saving and displays a validation message.

## US-07: Submit Purchase Order for Approval

*Epic: EPIC-02 - Purchase Order Management | Priority: Must Have | Story Points: 3*

**User Story**

As a Department Head, I want to submit a completed purchase order for approval, so that the management team can review the request before the purchase is made.

**Acceptance Criteria**

- The system must allow the Department Head to view saved draft purchase orders.
- The system must allow the Department Head to review all purchase order details before submission.
- The system must verify that all required fields are completed.
- The system must allow the Department Head to submit a valid purchase order for approval.
- The system must change the purchase order status from Draft to Pending Approval.
- The system must prevent users from submitting an incomplete purchase order.
- The system must record the submission date and the user who submitted the purchase order.
- The system must notify the responsible manager when a purchase order is submitted.

**Test Cases**

- **TC-01:** View saved draft purchase orders.
  - Expected Result: All draft purchase orders belonging to the Department Head are displayed.
- **TC-02:** Review purchase order details.
  - Expected Result: All products, quantities, prices, and total amounts are displayed correctly.
- **TC-03:** Submit a completed purchase order.
  - Expected Result: The purchase order is submitted successfully.
- **TC-04:** Verify purchase order status.
  - Expected Result: The status changes from Draft to Pending Approval.
- **TC-05:** Submit an incomplete purchase order.
  - Expected Result: The system prevents submission and displays a validation message.
- **TC-06:** Verify submission date and user.
  - Expected Result: The system records the correct submission date and submitting user.
- **TC-07:** Verify manager notification.
  - Expected Result: The responsible manager receives a notification about the submitted purchase order.
- **TC-08:** Check the required fields of a purchase order before submission.
  - Expected Result: The system verifies that all required fields are completed.

## US-08: Approve Purchase Order

*Epic: EPIC-02 - Purchase Order Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Headteacher, I want to review and approve purchase orders, so that I can ensure purchases are within the available department budget before they are made.

**Acceptance Criteria**

- The system must display all purchase orders waiting for approval.
- The system must allow the Headteacher to view the purchase order details, including products, quantities, and total cost.
- The system must display the available budget balance of the department.
- The system must verify that the purchase order total does not exceed the available department budget.
- The system must allow the Headteacher to approve a purchase order if sufficient budget is available.
- The system must prevent approval if the purchase order exceeds the available budget.
- The system must update the purchase order status to Approved after approval.
- The system must record the purchase order number and approval date.
- The system must update the remaining department budget after approval.

**Test Cases**

- **TC-01:** View purchase orders waiting for approval.
  - Expected Result: All pending purchase orders are displayed.
- **TC-02:** Review purchase order details.
  - Expected Result: Products, quantities, and total cost are displayed correctly.
- **TC-03:** Check available department budget.
  - Expected Result: The correct remaining budget is displayed.
- **TC-04:** Approve a purchase order within the available budget.
  - Expected Result: The purchase order is approved successfully.
- **TC-05:** Attempt to approve a purchase order exceeding the budget.
  - Expected Result: The system prevents approval and displays an appropriate message.
- **TC-06:** Verify purchase order status.
  - Expected Result: The status changes to Approved after successful approval.
- **TC-07:** Verify purchase order number and approval date.
  - Expected Result: The correct purchase order number and date are recorded.
- **TC-08:** Verify budget update after approval.
  - Expected Result: The remaining budget is reduced by the approved purchase order amount.
- **TC-09:** Check the purchase order total against the department budget.
  - Expected Result: The system verifies that the total does not exceed the available department budget.

## US-09: Reject Purchase Order

*Epic: EPIC-02 - Purchase Order Management | Priority: Must Have | Story Points: 3*

**User Story**

As a Headteacher, I want to reject a purchase order and provide a reason for rejection, so that the Department Head understands why the purchase request was not approved.

**Acceptance Criteria**

- The system must display all purchase orders waiting for approval.
- The system must allow the Headteacher to review purchase order details before making a decision.
- The system must allow the Headteacher to reject a purchase order.
- The system must require the Headteacher to provide a reason when rejecting a purchase order.
- The system must update the purchase order status to Rejected.
- The system must save the rejection reason and decision date.
- The system must notify the Department Head about the rejection.
- The system must allow the Department Head to view the rejection reason.

**Test Cases**

- **TC-01:** View pending purchase orders.
  - Expected Result: All purchase orders waiting for approval are displayed.
- **TC-02:** Review purchase order details.
  - Expected Result: All purchase order information is displayed correctly.
- **TC-03:** Reject a purchase order with a reason.
  - Expected Result: The purchase order is rejected successfully.
- **TC-04:** Reject a purchase order without providing a reason.
  - Expected Result: The system prevents rejection and displays a validation message.
- **TC-05:** Verify purchase order status.
  - Expected Result: The status changes to Rejected.
- **TC-06:** Verify rejection reason storage.
  - Expected Result: The rejection reason and decision date are saved correctly.
- **TC-07:** Verify department notification.
  - Expected Result: The Department Head receives a rejection notification.
- **TC-08:** View rejection reason.
  - Expected Result: The Department Head can view the reason for rejection.

## US-10: Track Purchase Order Status

*Epic: EPIC-02 - Purchase Order Management | Priority: Should Have | Story Points: 3*

**User Story**

As a Department Head, I want to track the status of my purchase orders, so that I can monitor their progress and know whether they have been approved, rejected, or completed.

**Acceptance Criteria**

- The system must display all purchase orders created by the Department Head.
- The system must display a unique purchase order number for each order.
- The system must display the current status of each purchase order.
- The system must support the following statuses: Draft, Pending Approval, Approved, Rejected, and Cancelled.
- The system must display the date when the purchase order was last updated.
- The system must allow the Department Head to search for a purchase order using its reference number.
- The system must update the displayed status whenever the purchase order status changes.
- The system must allow the Department Head to view the details of a selected purchase order.

**Test Cases**

- **TC-01:** View all department purchase orders.
  - Expected Result: All purchase orders created by the Department Head are displayed.
- **TC-02:** Verify purchase order reference numbers.
  - Expected Result: Each purchase order displays its correct unique reference number.
- **TC-03:** Verify current purchase order status.
  - Expected Result: The correct status is displayed for each purchase order.
- **TC-04:** Verify supported purchase order statuses.
  - Expected Result: The system correctly displays Draft, Pending Approval, Approved, Rejected, and Cancelled statuses.
- **TC-05:** Verify last updated date.
  - Expected Result: The system displays the correct date of the latest status update.
- **TC-06:** Search using a purchase order reference number.
  - Expected Result: The matching purchase order is displayed.
- **TC-07:** Verify automatic status updates.
  - Expected Result: The displayed status changes when the purchase order status is updated.
- **TC-08:** Open purchase order details.
  - Expected Result: All details of the selected purchase order are displayed correctly.

## US-11: Cancel Purchase Order

*Epic: EPIC-02 - Purchase Order Management | Priority: Should Have | Story Points: 5*

**User Story**

As a Headteacher, I want to cancel a purchase order under exceptional circumstances, so that unnecessary purchases can be stopped and the department's budget records can be updated correctly.

**Acceptance Criteria**

- The system must allow the Headteacher to select an existing purchase order for cancellation.
- The system must allow cancellation only for purchase orders that have not been completed.
- The system must require the Headteacher to provide a reason for cancellation.
- The system must update the purchase order status to Cancelled.
- The system must record the cancellation date and reason.
- The system must notify the Central Purchasing Section (CPS) about the cancellation.
- The system must update the department's budget records to reflect the cancelled purchase order.
- The system must allow authorized users to view the cancellation details.

**Test Cases**

- **TC-01:** Select an existing purchase order for cancellation.
  - Expected Result: The selected purchase order details are displayed.
- **TC-02:** Cancel an eligible purchase order.
  - Expected Result: The system allows the cancellation process to continue.
- **TC-03:** Attempt to cancel a completed purchase order.
  - Expected Result: The system prevents cancellation and displays an appropriate message.
- **TC-04:** Cancel a purchase order without providing a reason.
  - Expected Result: The system prevents cancellation and requests a cancellation reason.
- **TC-05:** Cancel a purchase order with a valid reason.
  - Expected Result: The purchase order status changes to Cancelled.
- **TC-06:** Verify cancellation details.
  - Expected Result: The cancellation date and reason are saved correctly.
- **TC-07:** Verify CPS notification.
  - Expected Result: The Central Purchasing Section receives the cancellation notification.
- **TC-08:** Verify budget adjustment.
  - Expected Result: The department's budget records are updated to reflect the cancelled purchase order.
- **TC-09:** View cancellation details.
  - Expected Result: Authorized users can view the cancellation date and reason.

## US-12: View Supplier Catalogue

*Epic: EPIC-03 - Supplier & Product Management | Priority: Must Have | Story Points: 3*

**User Story**

As a Department Head, I want to view available supplier catalogues, so that I can explore products and identify suitable suppliers for my department's purchasing needs.

**Acceptance Criteria**

- The system must allow authorized users to access available supplier catalogues.
- The system must display the supplier name for each catalogue.
- The system must display product names and descriptions.
- The system must display available product prices.
- The system must display product codes where available.
- The system must allow users to open and view individual product details.
- The system must display the latest available catalogue information.
- The system must display a message when no catalogue is available.

**Test Cases**

- **TC-01:** Open the supplier catalogue section.
  - Expected Result: Available supplier catalogues are displayed.
- **TC-02:** Verify supplier names.
  - Expected Result: Each catalogue displays the correct supplier name.
- **TC-03:** Verify product information.
  - Expected Result: Product names and descriptions are displayed correctly.
- **TC-04:** Verify product prices.
  - Expected Result: The correct available prices are displayed.
- **TC-05:** Verify product codes.
  - Expected Result: Product codes are displayed where available.
- **TC-06:** Open an individual product.
  - Expected Result: The selected product details are displayed.
- **TC-07:** Verify catalogue information.
  - Expected Result: The latest available catalogue information is displayed.
- **TC-08:** Open the catalogue section when no catalogues exist.
  - Expected Result: The system displays an appropriate message.

## US-13: Search Products by Name or Product Code

*Epic: EPIC-03 - Supplier & Product Management | Priority: Must Have | Story Points: 3*

**User Story**

As a Department Head, I want to search for products by name or product code, so that I can quickly find the items needed by my department.

**Acceptance Criteria**

- The system must provide a search field for finding products.
- The system must allow users to search using a product name.
- The system must allow users to search using a product code.
- The system must display products matching the search criteria.
- The system must display the product name, code, supplier, and available price in the search results.
- The system must allow users to open a product to view its full details.
- The system must display an appropriate message when no matching products are found.
- The system must allow users to clear the search and perform a new search.

**Test Cases**

- **TC-01:** Search for a product using its name.
  - Expected Result: Products matching the entered name are displayed.
- **TC-02:** Search for a product using its product code.
  - Expected Result: Products matching the entered code are displayed.
- **TC-03:** Search for a product with multiple matching results.
  - Expected Result: All matching products are displayed.
- **TC-04:** Verify product information in search results.
  - Expected Result: Product name, code, supplier, and available price are displayed correctly.
- **TC-05:** Open a product from the search results.
  - Expected Result: The full details of the selected product are displayed.
- **TC-06:** Search for a non-existing product.
  - Expected Result: The system displays a message indicating that no matching products were found.
- **TC-07:** Clear the search field.
  - Expected Result: The search field is cleared and users can perform a new search.
- **TC-08:** Open the product search.
  - Expected Result: A search field for finding products is available.

## US-14: Compare Supplier Prices

*Epic: EPIC-03 - Supplier & Product Management | Priority: Should Have | Story Points: 5*

**User Story**

As a Department Head, I want to compare prices of the same product from different suppliers, so that I can select the most cost-effective supplier for my department.

**Acceptance Criteria**

- The system must allow users to select a product for price comparison.
- The system must display all suppliers offering the selected product.
- The system must display the price offered by each supplier.
- The system must display the supplier name and product details.
- The system must allow users to compare available prices side by side.
- The system must identify the lowest available price.
- The system must display a message when no alternative supplier prices are available.
- The system must allow users to open the selected supplier's details.

**Test Cases**

- **TC-01:** Select a product for price comparison.
  - Expected Result: The system retrieves available supplier offers for the selected product.
- **TC-02:** View suppliers offering the same product.
  - Expected Result: All suppliers offering the selected product are displayed.
- **TC-03:** Verify supplier prices.
  - Expected Result: Each supplier's price is displayed correctly.
- **TC-04:** Compare prices from multiple suppliers.
  - Expected Result: Prices are displayed side by side for comparison.
- **TC-05:** Identify the lowest available price.
  - Expected Result: The system correctly identifies the supplier offering the lowest price.
- **TC-06:** Compare a product with only one available supplier.
  - Expected Result: The system displays the available supplier without showing unavailable alternatives.
- **TC-07:** Compare a product with no supplier offers.
  - Expected Result: The system displays an appropriate message indicating that no offers are available.
- **TC-08:** Open supplier details.
  - Expected Result: The selected supplier's information is displayed correctly.
- **TC-09:** Verify supplier and product details in the comparison.
  - Expected Result: The supplier name and product details are displayed correctly.

## US-15: View Supplier Information

*Epic: EPIC-03 - Supplier & Product Management | Priority: Should Have | Story Points: 3*

**User Story**

As a Department Head, I want to view supplier information, so that I can identify suitable suppliers and contact them when necessary.

**Acceptance Criteria**

- The system must display a list of available suppliers.
- The system must display the supplier's company name.
- The system must display available supplier contact information.
- The system must display the supplier's address and telephone number where available.
- The system must display the products and categories offered by each supplier.
- The system must allow users to open individual supplier profiles.
- The system must display the latest available supplier information.
- The system must display an appropriate message when supplier information is unavailable.

**Test Cases**

- **TC-01:** Open the supplier information section.
  - Expected Result: The available suppliers are displayed.
- **TC-02:** View supplier company names.
  - Expected Result: The correct supplier names are displayed.
- **TC-03:** View supplier contact information.
  - Expected Result: Available contact details are displayed correctly.
- **TC-04:** View supplier address and telephone number.
  - Expected Result: The available address and telephone number are displayed.
- **TC-05:** View products offered by a supplier.
  - Expected Result: The supplier's available products and categories are displayed.
- **TC-06:** Open an individual supplier profile.
  - Expected Result: The selected supplier's information is displayed.
- **TC-07:** Verify supplier information updates.
  - Expected Result: The latest available supplier information is displayed.
- **TC-08:** View an unavailable supplier profile.
  - Expected Result: The system displays an appropriate message.

## US-16: View Supplier Special Offers

*Epic: EPIC-03 - Supplier & Product Management | Priority: Should Have | Story Points: 3*

**User Story**

As a Department Head, I want to view special offers and deals provided by suppliers, so that I can identify cost-saving opportunities when purchasing products for my department.

**Acceptance Criteria**

- The system must display available special offers from registered suppliers.
- The system must display the supplier providing each offer.
- The system must display the products included in each special offer.
- The system must display the original price and discounted price where available.
- The system must display the offer's validity period where available.
- The system must allow users to view the details of each special offer.
- The system must distinguish between active and expired offers.
- The system must display an appropriate message when no special offers are available.

**Test Cases**

- **TC-01:** Open the special offers section.
  - Expected Result: All available special offers are displayed.
- **TC-02:** View the supplier providing an offer.
  - Expected Result: The correct supplier name is displayed.
- **TC-03:** View products included in an offer.
  - Expected Result: The included products are displayed correctly.
- **TC-04:** Verify original and discounted prices.
  - Expected Result: Both prices are displayed correctly where available.
- **TC-05:** Verify offer validity period.
  - Expected Result: The offer's start and end dates are displayed where available.
- **TC-06:** Open a special offer.
  - Expected Result: All available offer details are displayed.
- **TC-07:** View expired offers.
  - Expected Result: Expired offers are clearly distinguished from active offers.
- **TC-08:** Open the offers section when no offers exist.
  - Expected Result: The system displays an appropriate message.

## US-17: Record Supplier Invoice

*Epic: EPIC-04 - Invoice & Payment Management | Priority: Must Have | Story Points: 5*

**User Story**

As an Accounts Officer, I want to record supplier invoices in the system, so that all received invoices are stored and managed accurately.

**Acceptance Criteria**

- The system allows the Accounts Officer to create a new invoice record.
- The invoice must include the invoice number, supplier, invoice date, due date, and total amount.
- The system must prevent duplicate invoice numbers for the same supplier.
- The invoice must be saved successfully and assigned a unique system ID.
- Required fields must be validated before saving.

**Test Cases**

- **TC-01:** Create an invoice with all valid required information.
  - Expected Result: The invoice record is created, saved successfully and assigned a unique system ID.
- **TC-02:** Try to save an invoice without a supplier.
  - Expected Result: Validation fails because the supplier is a required field, and the invoice is not saved.
- **TC-03:** Try to create a duplicate invoice number for the same supplier.
  - Expected Result: The system prevents the duplicate invoice number for the same supplier.
- **TC-04:** Verify that the saved invoice appears in the system.
  - Expected Result: The saved invoice appears in the system with its unique system ID.
- **TC-05:** Verify the contents of an invoice record.
  - Expected Result: The record includes the invoice number, supplier, invoice date, due date and total amount.

## US-18: Verify Invoice Against Purchase Order

*Epic: EPIC-04 - Invoice & Payment Management | Priority: Must Have | Story Points: 5*

**User Story**

As an Accounts Officer, I want to verify supplier invoices against their purchase orders, so that invoice details and amounts can be checked before payment.

**Acceptance Criteria**

- The system allows the Accounts Officer to select a recorded supplier invoice.
- The system allows the invoice to be linked to an existing purchase order.
- The Accounts Officer can compare invoice details with the purchase order.
- The system must identify differences in quantities or amounts.
- The invoice verification result must be recorded.
- An invoice with discrepancies must not be marked as verified.

**Test Cases**

- **TC-01:** Verify an invoice that matches its purchase order.
  - Expected Result: The invoice is linked to its purchase order, no differences are identified, and the verification result is recorded.
- **TC-02:** Try to verify an invoice with a different amount.
  - Expected Result: The system identifies the difference in amount, and the invoice is not marked as verified.
- **TC-03:** Try to link an invoice to a non-existing purchase order.
  - Expected Result: The link is not accepted because an invoice can only be linked to an existing purchase order.
- **TC-04:** Check that discrepancies are identified.
  - Expected Result: The system identifies the differences in quantities or amounts between the invoice and the purchase order.
- **TC-05:** Verify that an invoice with discrepancies cannot be marked as verified.
  - Expected Result: The system does not allow the invoice to be marked as verified.
- **TC-06:** Select a recorded supplier invoice.
  - Expected Result: The Accounts Officer can select the recorded invoice.
- **TC-07:** Compare invoice details with the linked purchase order.
  - Expected Result: The Accounts Officer can compare the invoice details with the purchase order.

## US-19: Record Supplier Payment

*Epic: EPIC-04 - Invoice & Payment Management | Priority: Must Have | Story Points: 5*

**User Story**

As a Finance Officer, I want to record payments made to suppliers, so that the organization can maintain accurate payment records.

**Acceptance Criteria**

- The system allows the Finance Officer to select an invoice eligible for payment.
- The system allows the Finance Officer to enter the payment amount and payment date.
- The system allows the payment method to be recorded.
- The system must prevent payments exceeding the outstanding invoice amount.
- The system must update the invoice payment status after recording a payment.
- The system must store the payment details for future reference.

**Test Cases**

- **TC-01:** Record a valid payment for an invoice.
  - Expected Result: The payment is recorded with its amount, date and payment method, and the invoice payment status is updated.
- **TC-02:** Try to record a payment greater than the outstanding amount.
  - Expected Result: The system prevents the payment because it exceeds the outstanding invoice amount.
- **TC-03:** Try to record a payment without selecting an invoice.
  - Expected Result: The payment is not recorded because an eligible invoice must be selected.
- **TC-04:** Verify that the invoice status is updated after payment.
  - Expected Result: The invoice payment status is updated after the payment is recorded.
- **TC-05:** Check that payment details are saved correctly.
  - Expected Result: The payment amount, date and method are stored and available for future reference.
- **TC-06:** Select an invoice eligible for payment.
  - Expected Result: The Finance Officer can select the eligible invoice.

## US-20: View Invoice and Payment Status

*Epic: EPIC-04 - Invoice & Payment Management | Priority: Should Have | Story Points: 3*

**User Story**

As a Finance Officer, I want to view invoice and payment statuses, so that I can monitor outstanding invoices and completed payments.

**Acceptance Criteria**

- The system displays a list of recorded supplier invoices.
- The system displays the invoice number, supplier name, total amount, and due date.
- The system displays the payment status of each invoice.
- The payment status must indicate whether the invoice is unpaid, partially paid, or fully paid.
- The Finance Officer can view the payment history of an invoice.
- The system allows invoices to be searched by invoice number or supplier name.

**Test Cases**

- **TC-01:** View all recorded supplier invoices.
  - Expected Result: A list of recorded supplier invoices is displayed with invoice number, supplier name, total amount and due date.
- **TC-02:** Check the displayed payment status of an unpaid invoice.
  - Expected Result: The payment status is displayed as unpaid.
- **TC-03:** Check the displayed payment status of a partially paid invoice.
  - Expected Result: The payment status is displayed as partially paid.
- **TC-04:** Check the displayed payment status of a fully paid invoice.
  - Expected Result: The payment status is displayed as fully paid.
- **TC-05:** Search for an invoice using its invoice number.
  - Expected Result: The invoice matching the entered invoice number is displayed.
- **TC-06:** View the payment history of an invoice.
  - Expected Result: The payment history of the selected invoice is displayed.
- **TC-07:** Search for invoices using a supplier name.
  - Expected Result: The recorded invoices matching the entered supplier name are displayed.

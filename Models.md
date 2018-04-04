### User

 * Name
 * Date created
 * Address details
 * Pre-employment health questionnaire (Document)
 * Return to work questionnaire (Document)
 * Staff Induction Programme (Document)
 * Training Record (Document)
 * Other Documents (O2M)

### Product Type

 * Name
 * Ingredient Types (Formset)

### Product

 * Product Type
 * Date of infusion/sous-vide
 * Ingredients (Formset)
 * * Name
 * * Quantity
 * Date of bottling
 * Best before
 * Yield
 * Yield container breakdown (Formset)
 * * Container
 * * Cap
 * * Breakdown

### Packaging Type
 * Name
 * Size

### Packaging
 * Container Type
 * Batch Number

### Ingredient Type
 * Name

### Ingredient
 * Ingredient Type
 * Batch Code
 * Intake

### Document

 * Author (User)
 * Date uploaded
 * Form
 * User

### SalsaSheet

 * Author (User)
 * Date
 * Form name
 * Edit (JSONField)
 *  * {'Edit date', 'Edit note'}
 * > Documents

### Complaint(Form)

 * Reason [Bacteria, Packaging, Foreign Body, Other]
 * Products > []
 * Total stock effected

### Complaint(SalsaSheet)

 * Type [Food safety, specification]
 * Complainant Name
 * Complainant Address
 * Complainant Phone
 * Product
 * Method of complaint
 * Complaint Description
 * Investigated by user (User)
 * Complaint Cause
 * Corrective action
 * Date of corrective action completion
 * Date of reply to customer

### Glass Audit (SalsaSheet)

 * Area (Area)
 * Container (Container)
 * Containers broken
 * Action taken

### Glass Breakage Report (SalsaSheet)
 * Area (Area)
 * Details
 * Area cleared?

### Supplier
 * Name
 * Location
 * Phone
 * Address

### Intake of goods (SalsaSheet)
 * Goods (Formset)
 * * Product Type
 * * Batch Code
 * * Condition
 * * Supplier (Supplier)
 * * Status [Accept, Hold, Reject]

### Plaster Log (SalsaSheet)
 * Recipient
 * Check plaster?
 * Check time
 * Check author

### Non Conformance Log (SalsaSheet)
???

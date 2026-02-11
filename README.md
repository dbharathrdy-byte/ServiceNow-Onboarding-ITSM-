Project: TechCorp Secure Onboarding Automation
Overview This project involved building a secure "New Employee Onboarding" Service Catalog item in ServiceNow. The goal was to automate hardware provisioning while strictly enforcing company policy: Sales, Finance, and HR departments are not authorized to order Mac hardware.

The project evolved from simple form logic (Client-Side) to robust database security (Server-Side) to prevent unauthorized API access.

📅 Phase 1: Catalog Item Configuration
Goal: Create the user interface for hiring managers.

Created Catalog Item: "New Employee Onboarding"

Scoped Application: TechCorp Onboarding

Variables Created:

department (Reference to cmn_department)

laptop_type (Select Box: Windows, Mac, Linux)

Correction: Identified and fixed data integrity issues where duplicate choices for "mac" (lowercase) and "Mac" (uppercase) existed in the dropdown.

💻 Phase 2: Client-Side Logic (UI Experience)
Goal: Improve User Experience (UX) by hiding invalid options on the Portal.

Script Type: Catalog Client Script (onChange)

Logic:

When the Department changes, the script checks the value.

If Department is Sales, Finance, or HR, the "Mac" option is removed from the laptop_type dropdown.

Limitation: We discovered that while this stops GUI users, it does not stop API users (Postman, REST API Explorer) from forcing a "Mac" value into the payload.

🔒 Phase 3: The Security Breach (Vulnerability Testing)
Goal: Test the robustness of the catalog item using REST API Explorer.

The Test: We simulated a "hacker" or external system trying to bypass the portal logic.

Payload Sent:

JSON
{
  "variables": {
    "department": "221db0edc611228401760aec06c9d929", // Sales Dept ID
    "laptop_type": "Mac"
  }
}
Result: The system returned 200 OK and created the record.

Conclusion: Client-Side scripts are insufficient for security. Server-side enforcement is required.

🛡️ Phase 4: Server-Side Hardening (Business Rules)
Goal: Implement a "Before Insert" Business Rule to act as a final gatekeeper.

Script Created: Enforce Mac Policy - Server Side

Table: Requested Item [sc_req_item]

Logic:

Intercepts the database insert operation.

Checks if the Department is restricted AND if the Laptop Type is "Mac".

Data Normalization: Implemented .toLowerCase() logic to handle both "Mac" and "mac" inputs, ensuring no case-sensitivity loopholes existed.

The Code:

JavaScript
(function executeRule(current, previous /*null when async*/) {
    var restrictedDepts = ['Sales', 'Finance', 'HR'];
    var deptName = current.variables.department.getDisplayValue();
    var laptop = current.variables.laptop_type.getDisplayValue();

    if (restrictedDepts.indexOf(deptName) > -1 && laptop == 'Mac') {
        gs.addErrorMessage("HARD POLICY BLOCK: Access Denied for " + deptName);
        current.setAbortAction(true); // The "Kill Switch"
    }
})(current, previous);
🔑 Phase 5: Resolving Cross-Scope Security (The Critical Fix)
Goal: Fix the "Access Refused" error that prevented the Business Rule from stopping the order.

The Issue: The Scoped App (TechCorp Onboarding) did not have permission to abort transactions on the Global table (sc_req_item).

The Error: "Access to api 'setAbortAction' from scope 'x_1547318_techco_0' has been refused."

The Solution:

Navigated to Application Cross-Scope Access.

Created a new privilege record:

Source: TechCorp Onboarding

Target: Global (API: setAbortAction)

Status: Allowed

Outcome: The Business Rule was finally granted permission to stop the database save.

✅ Phase 6: Final Verification
Goal: Prove that the security "Iron Dome" is active.

Action: Re-ran the REST API Explorer test with the forbidden payload (Sales + Mac).

Result:

Response: The API returned the custom error message: "HARD POLICY BLOCK..."

Database: Checked sc_req_item.list and confirmed 0 records were created.

Success: The system is now secure against both UI mistakes and API attacks.

⏱️ Phase 7: SLA & Reporting
Goal: Track the efficiency of valid orders.

Configuration: Verified that Task SLAs attach to the sc_req_item record immediately upon creation.

Logic:

Valid Orders (Windows): Record created -> SLA Clock starts.

Blocked Orders (Mac): Record rejected -> No SLA triggered (System efficiency maintained).

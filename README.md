# Northstar-Support-Deflection-MVP-Test-Checklist
Verify that the Northstar Support Deflection MVP correctly handles Order Status and Returns &amp; Refunds requests and allows users to navigate between the two support options.


Northstar Support Deflection MVP — Test Checklist


Owner: Brian Nthiwa


Priority: Medium


Purpose: Verify that the Northstar Support Deflection MVP correctly handles Order Status and Returns & Refunds requests and allows users to navigate between the two support options.

Test Cases


**TC-01 — Valid Order Status Request**

☐	Test Input: Enter a valid order ID that exists in the MVP’s test data.

☐	Action: Submit the Order Status request.

☐	Expected Result: The system accepts the order ID and displays the corresponding order status.

☐	Pass Criteria: The correct order status is displayed without an error.

☐	Result: Pass / Fail

**TC-02 — Invalid Order Status Request**

☐	Test Input: Enter an invalid or non-existent order ID.

☐	Action: Submit the Order Status request.

☐	Expected Result: The system does not return an incorrect order and provides a clear message indicating that the order could not be found or the input is invalid.

☐	Pass Criteria: The system handles the invalid request safely and displays an appropriate error or guidance message.

☐	Result: Pass / Fail

**TC-03 — Valid Returns & Refunds Request**

☐	Test Input: Submit a valid returns/refunds question supported by the MVP, such as asking how to return an order.

☐	Action: Select the Returns & Refunds option and submit the request.

☐	Expected Result: The system provides the appropriate returns/refunds information or instructions.

☐	Pass Criteria: The user receives a relevant and understandable response to the valid request.

☐	Result: Pass / Fail

**TC-04 — Invalid Returns & Refunds Request**

☐	Test Input: Submit an unsupported, incomplete, or invalid returns/refunds request.

☐	Action: Submit the request through the Returns & Refunds option.

☐	Expected Result: The system does not provide misleading information and instead gives an appropriate error, clarification, or fallback response.

☐	Pass Criteria: The system handles the invalid request gracefully and does not crash or provide an unrelated answer.

☐	Result: Pass / Fail

**TC-05 — Navigation Between Support Options**

☐	Test Input: Start from the main support screen.

☐	Action: Select Order Status, return to the support options, then select Returns & Refunds. Repeat the navigation in the opposite direction if supported.

☐	Expected Result: The user can move between Order Status and Returns & Refunds without becoming stuck or losing access to the support options.

☐	Pass Criteria: Both support options can be accessed successfully and navigation controls work as intended.

☐	Result: Pass / Fail

**Overall Pass Criteria**

The MVP passes this checklist when:

☐	All five test cases have been executed.

☐	Valid Order Status requests produce the expected response.

☐	Invalid Order Status requests are handled appropriately.

☐	Valid Returns & Refunds requests produce the expected response.

☐	Invalid Returns & Refunds requests are handled appropriately.

☐	Users can navigate successfully between the two support options.

☐	No tested scenario causes the MVP to crash or produce misleading results.

Definition of Done: At least five test cases are documented and ready for execution against the Northstar Support Deflection MVP.

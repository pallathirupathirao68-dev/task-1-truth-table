Task 1 - Digital Logic & Truth Table | SWYNEX Internship

Name: Palla Thirupathi Rao

Project Overview:

In this task, I designed a Truth Table for a Digital Logic Circuit.

Inputs: reset, enable, input_a, input_b
Output: expected_output

Logic Used:
Output = input_a AND input_b

Assumptions:
Clock: Positive Edge Triggered, 50MHz
Reset: Active-High
Enable: Active-High

Validation:
Case 1 - Normal: r=0, e=1, a=1, b=1 -> Expected 1, Observed 1 -> PASS
Case 2 - Missing Input: r=0, e=1, a=1, b=empty -> Expected Invalid, Observed Invalid -> PASS
Case 3 - Constraint Violation: r=1, e=1, a=1, b=1 -> Expected 0, Observed 0 -> PASS

Conclusion:
I verified all 10 combinations. The Truth Table is correct and validated.

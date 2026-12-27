SENSOR MONITOR – VALIDATION RESULTS

Project

SWYNEX Embedded Systems Internship – Task 1

Test T01 – Normal Input

Input: SAMPLE-0001

- Sensor: voltage
- Value: 42
- Threshold: 60
- Status: open

Expected result: Accept the record because all required fields are present and the values have the expected formats.

Observed result: Manual inspection confirms that all six fields are present and the sensor type is supported.

Result: PASS

Evidence: Original practice-data.csv, SAMPLE-0001.

Test T02 – Missing Input

Test input: A synthetic record with the sample_id field missing.

Expected result: Reject the record because sample_id is required.

Observed result: Manual validation identifies the missing sample_id field.

Result: PASS

Evidence: Synthetic missing-field test case.

Test T03 – Constraint Violation

Test input: A synthetic record with sensor = pressure.

Expected result: Reject the record because pressure is not a supported sensor type.

Observed result: Manual validation identifies pressure as an unsupported sensor type.

Result: PASS

Evidence: Synthetic invalid-sensor test case.

Validation Method

All three cases were checked manually against the documented interface requirements. No automated test program was executed.

Conclusion

Three validation cases were reviewed: normal input, missing input and invalid sensor type. The results demonstrate the documented interface requirements using supplied and clearly labelled synthetic test cases.

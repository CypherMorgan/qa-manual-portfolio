# Test Cases – Web Form Validation

## TC-01: Name field should reject numeric input
**Steps**
1. Enter numeric values (e.g., 12345) in the First Name field
2. Fill other required fields
3. Click Submit

**Expected Result**
- Validation error shown OR numeric input blocked

---

## TC-02: Name field should accept alphabetic characters
**Steps**
1. Enter alphabetic name
2. Submit form

**Expected Result**
- Form submits successfully

---

## TC-03: Date of Birth should not allow future dates
**Steps**
1. Select a future date in DOB field
2. Submit form

**Expected Result**
- Future date blocked OR validation error shown

---

## TC-04: Popup dismissal behavior consistency
**Steps**
1. Submit valid form
2. Close popup using different methods

**Expected Result**
- Form behavior remains consistent regardless of dismissal method

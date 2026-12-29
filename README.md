# Cloud Provisioning - P2 Licensing in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Fully Provisioning Accounts with P2 Licenses for Users (Azure)</h1>
This tutorial outlines the process of fully provisioning user accounts, assigning created users a
P2 license in Entra ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Assigned Licenses</h2>
<p>
<img width="958" height="373" alt="Screenshot 2026-06-25 114723" src="https://github.com/user-attachments/assets/cc69ec7c-d5fc-4fdd-b9d9-4a3181adb920" 

</p>
<p>
Assigned P2 license to user Chris Walker.
</p>
<br />
<p>
<img width="959" height="381" alt="Screenshot 2026-06-25 114825" src="https://github.com/user-attachments/assets/41105ef4-2b12-413b-a899-0475f765c0be" 

</p>
<p>
Assigned P2 license to user John Doe.
</p>
<br />


---

## Security objective and validation plan

**Entra ID license provisioning.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: P2 licenses assigned to two lab accounts. The public rendered README contains 3 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add seat availability, entitlement comparison and cleanup.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Compare approved entitlement and assigned test SKUs; review excess assignment.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.

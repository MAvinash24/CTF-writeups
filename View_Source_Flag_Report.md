# View Source — Flag Report

## Target

`http://clear-ctf-alb-1073420356.ap-south-1.elb.amazonaws.com`

## Discovery process

1. Inspected the public JavaScript source and source map. The exposed `main.min.js.map` revealed the internal portal path:

   `/0U2lNPG9__k-dTFTx-rO8cDRkSk`

2. Opened the portal path and viewed its HTML source. The source comment instructed:

   - recover `_recovery` from `analytics.js`
   - recover `_compat` from `vendor.js`
   - Base64-decode both fragments and concatenate them

3. Decoded `_recovery` from the analytics bundle:

   `Q2xl` + `YXJA` → `Clear@`

4. Decoded `_compat` from the vendor bundle:

   `MjAy` + `NCE=` → `2024!`

5. Combined password:

   `Clear@2024!`

6. The exposed runtime configuration identified the portal username as `clearadmin`.
7. Logged in to the portal using `clearadmin` / `Clear@2024!`.
8. The authenticated dashboard source displayed the flag directly.

## Flag

`CLEAR_f7ag2_ea489183`

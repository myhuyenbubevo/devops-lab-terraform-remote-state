# Submission

Fork URL: https://github.com/myhuyenbubevo/devops-lab-terraform-remote-state

## Files to commit

- [x] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ terraform -chdir=terraform apply -replace='aws_ssm_parameter.clippy["code_length"]'

╷
│ Error: Error acquiring the state lock
│
│ Error message: operation error S3: PutObject, https response error StatusCode: 412, RequestID: E0WWYFJ4Z6A0VEN7, HostID: T//kPobfHtZblu8p8BofIzdl1lmIk6rnAMtGIgWDwiRIGtm4nsGh+6fwAXLwDueXUiUbZBaNjkY=, api error
│ PreconditionFailed: At least one of the pre-conditions you specified did not hold
│ Lock Info:
│   ID:        72025912-8109-71bb-5baf-780bbab7520a
│   Path:      clippy-tfstate-my-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       buvo@LAPTOP-HJM98DG3
│   Version:   1.17.3
│   Created:   2026-12-11 13:35:04.033762789 +0000 UTC
│   Info:
│
│
│ Terraform acquires a state lock to protect the state from being written
│ by multiple users at the same time. Please resolve the issue above and try
│ again. For most commands, you can disable locking with the "-lock=false"
│ flag, but this is not recommended.

1. Terraform created a lock file  clippy/staging/terraform.tfstate.tflock 
2. terraform -chdir=terraform force-unlock 

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ aws s3api list-object-versions --bucket clippy-tfstate-my-686699774218 --prefix clippy/staging/terraform.tfstate --query 'Versions[].[Key,VersionId,IsLatest,LastModified]' --output table
-----------------------------------------------------------------------------------------------------------------------
|                                                 ListObjectVersions                                                  |
+------------------------------------------+------------------------------------+--------+----------------------------+
|  clippy/staging/terraform.tfstate        |  WuZzIF8TX6bcYBB.C8KaBZFUYqMDT39G  |  True  |  2026-12-11T14:03:15+00:00 |
|  clippy/staging/terraform.tfstate        |  MYQL7g6mvcipIcF3KtUgrRBDkEyb5Gfj  |  False |  2026-12-11T13:59:25+00:00 |
|  clippy/staging/terraform.tfstate        |  L6VqEPYmq4WGrzLjB15ZapbUWZ0zdAdN  |  False |  2026-12-11T13:56:19+00:00 |
|  clippy/staging/terraform.tfstate        |  XkUBlO_wXMZpaKTy4Ld0FZWhl7iM8Z6G  |  False |  2026-12-11T13:31:04+00:00 |
|  clippy/staging/terraform.tfstate        |  CVOrTQY8OqnUGm7VeR0IyOlVcXPr_5Ta  |  False |  2026-12-11T13:17:06+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  .1p5gOZgvOvDn6_t5Q0C3LeI.hv4mk1s  |  False |  2026-12-11T14:05:59+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  ryrb5RjW9EE5G4fCzFBjThBpI2uN4oCO  |  False |  2026-12-11T14:03:23+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  a2FkFvbqhxzO2F5zHHJ.3Hrq1EtKuzHN  |  False |  2026-12-11T14:03:03+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  ZnY7tkmUvuUtsThqG1iJtySOaOop73JH  |  False |  2026-12-11T14:01:45+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  qwnp6DUBmHJgKSP5s2bDB322iDzez54G  |  False |  2026-12-11T14:01:33+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  rse9cgwTSVPQjk9K0X8HMSDhEBYeir61  |  False |  2026-12-11T13:56:05+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  DJRy5fqrw.h3T3vVhyg1Bc51Ncpp8_Vm  |  False |  2026-12-11T13:55:40+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  wnDhOtMntec1hkounrVwJYeJStXCIG0X  |  False |  2026-12-11T13:38:42+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  txMi0vwdTHnZSdWhW1w1nHeXGbVYu0lt  |  False |  2026-12-11T13:37:26+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  J_JhVpEAJQeonZ0JDLvEQ3w8bcOUTJ0W  |  False |  2026-12-11T13:36:58+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  .VOj_3oMEBmh_1Bk93nUvBGn0OSIW7uv  |  False |  2026-12-11T13:35:05+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  fbj2ua0xe0YMcNnwJzpOycNyZAvlIaek  |  False |  2026-12-11T13:31:34+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  LHi_B1VlBhqrSDPfvS9WKlbYhepEFJ.P  |  False |  2026-12-11T13:30:55+00:00 |
|  clippy/staging/terraform.tfstate.tflock |  wMK3NtoNnzcffzM0QCSRSlX_fx7N0D_C  |  False |  2026-12-11T13:17:02+00:00 |
+------------------------------------------+------------------------------------+--------+----------------------------+

 I downloaded that specific version using `aws s3api get-object --version-id XkUBlO_wXMZpaKTy4Ld0FZWhl7iM8Z6G old.tfstate` and uploaded it back as the new latest version using `aws s3api put-object --body old.tfstate`.
After reverting `main.tf` back to `"300"`, `terraform plan` did **not** say "No changes". Instead, it reported **`Plan: 0 to add, 1 to change, 0 to destroy`** because the real SSM parameter in AWS was still set to `"3"` and needed to be updated back to `"300"`.


### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ ./verify.sh
Your handle (from your IAM user name): my
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-my-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-my-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ ./verify-teardown.sh
Checking account 686699774218
Your handle: my
PASS  no parameters under /clippy/my/staging
PASS  the state bucket clippy-tfstate-my-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$

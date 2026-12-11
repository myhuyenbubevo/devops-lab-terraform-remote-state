## Part 0

buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ python3 -m json.tool terraform/terraform.tfstate | head -40
{
    "version": 4,
    "terraform_version": "1.17.3",
    "serial": 4, // means state was changed 4x
    "lineage": "b75ce212-79dd-73c7-3b2b-d3d5e997fb2a",
    "outputs": {},
    "resources": [
        {
            "mode": "data",
            "type": "external",
            "name": "me",
            "provider": "provider[\"registry.terraform.io/hashicorp/external\"]",
            "instances": [
                {
                    "schema_version": 0,
                    "attributes": {
                        "id": "-",
                        "program": [
                            "bash",
                            "./../.lab/handle.sh",
                            "--json"
                        ],
                        "query": null,
                        "result": {
                            "student": "my" // meeee
                        },
                        "working_dir": null
                    },
                    "sensitive_attributes": [],
                    "identity_schema_version": 0
                }
            ]
        },
        {
            "mode": "managed",
            "type": "aws_ssm_parameter",
            "name": "clippy",
            "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
            "instances": [
                {
Q1: 
Sczenario A: copy folder: they will be overwrited the whole time and no versioning exist
Sczenario B: no state data means no state means you created a new state and loose all states before. It will create something new
Q2: 
because .tfstate has confidential data that should not be shared.

## Part 1
clippy-tfstate-my-686699774218
create variable B: B=clippy-tfstate-$(.lab/handle.sh)-$(aws sts get-caller-identity --query Account --output text)

create bucket in S3 - Region us-east-1
buvo@LAPTOP-HJM98DG3:~/devops-lab-terraform-remote-state$ aws s3api create-bucket --bucket $B --region us-east-1

{
    "Location": "/clippy-tfstate-my-686699774218",
    "BucketArn": "arn:aws:s3:::clippy-tfstate-my-686699774218"
}

enable versioning:
aws s3api put-bucket-versioning --bucket $B --versioning-configuration Status=Enabled

enable encrypting:
aws s3api put-bucket-encryption --bucket $B --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

block publick access:
aws s3api put-public-access-block --bucket $B --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

Q1: Chicken and the Egg problem
Q2:  manually creation of the first state of the bucket or seperate remote backend

## Part 2

terraform -chdir=terraform fmt //change format means make it look good again 
aws s3api list-object-versions --bucket clippy-tfstate-my-686699774218
 --query 'Versions[].[Key,VersionId,LastModified]' --output table

## Part 3

terraform -chdir=terraform apply -replace='aws_ssm_parameter.clippy["code_length"]'
aws s3 ls s3://clippy-tfstate-my-686699774218/ --recursive

Q: because someone could be already working and unlock opens it again. It might happen again that 2 people work on the same

## Part 4

check if 300 -> 3 aws ssm get-parameter --name /clippy/my/staging/cache_ttl
aws s3api list-object-versions --bucket clippy-tfstate-my-686699774218 --prefix clippy/staging/terraform.tfstate --query 'Versions[].[Key,VersionId,IsLatest,LastModified]' --output table // checks the versions
aws s3api get-object --bucket clippy-tfstate-my-686699774218 --key clippy/staging/terraform.tfstate --version-id DEINE-KOPIERTE-VERSION-ID old.tfstate // download latest version
aws s3api put-object --bucket clippy-tfstate-my-686699774218 --key clippy/staging/terraform.tfstate --body old.tfstate // update 






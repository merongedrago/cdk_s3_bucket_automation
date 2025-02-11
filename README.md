# Meron_Gedrago_mini_project_3


## Structure for this project 

```
.
├── README.md
├── bin
├── cdk.json
├── cdk.out
├── jest.config.js
├── lib
├── node_modules
├── package-lock.json
├── package.json
├── test
├── tsconfig.json
└── visuals

```

## Purpose of the project 

This project to create an S3 bucket through CDK, showing an alternative of creating an S3 bucket without manually creating it in AWS console.

## Steps taken 

### 1. Create IAM user and AWS configure 

I created an IAM user with policies, create access keys then run `aws configure` and put in the secrets. 

### 2. Create a CDK template project

Before creating the CDK template, ensure that the folder is empty then run `cdk init app --language=typescript`

### 3. Edit the 'lib/meron_gedrago_mini_project_3-stack.ts' 

I updated this typescript file using Claude so the CDK would be able to create S3 bucket with encryption, version control and added part of the name of the project to the bucket name. (Choosing a specific name for a bucket is hard as it has to be unique of all AWS accounts so I wanted to ensure my name is in it but not name it as there might be one already existing with that name)

![Image1](visuals/claude.png)

### 3. Deploy the CDK 

After making the edits, run the following commands to deploy the cdk and for it to create the s3 buckets in AWS. (as pictured below)

![Image1](visuals/deployment.png)

![Image1](visuals/deployed.png)

### 4. Results  

After deployment, we can see the buckets created in the S3 console. There are two buckets created, one that I have spcified that starts with "merongedragominiproject3" and another one that is created automatically by CDK during deployment to store assets. 

![Image1](visuals/created_bucket.png)



# References 
[JeremyTan_IDS721_Week3](https://gitlab.com/jeremymtan/jeremytan_ids721_week3).

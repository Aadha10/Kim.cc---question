When working on the AWS finance tracker project, I had to integrate multiple AWS services like EC2,S3,DynamoDB and Amplify.
But I was facing issues,the system kept failing and I coudlnt figure out why.
I decided to break things down and check each each service individually. Thats when I realised that a mix of IAM permissions
and security group rules were preventing the services talking to each other.
Once I fixed them and updated the networking rules, everything worked and the system become stable,
This experience really helped me improve my debugging skills in cloud computing.
It also gave me a deeper understanding of AWS architecture.

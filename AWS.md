# AWS

Common AWS commands, how-tos, scripts

## Query metadata service

  ```bash
  # get token
  TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

  # query security creds
  curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
  ```

## install aws cli

Alpine

Debian

```bash
apt-get update && apt-get -y install python3-pip
pip install --upgrade pip
pip3 install awscli
```

## test sns access in pod

 ```bash
 # kc exec into pod
 export AWS_DEFAULT_REGION=us-west-2
 aws sns list-topics
 ```
 
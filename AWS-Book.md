
[![](https://images-na.ssl-images-amazon.com/images/P/B09X9JVR7Q.09._PC__.jpg)](https://amazon.jp/dp/B09X9JVR7Q)


```shell
$ aws ec2 describe-vpcs ¥
  --filters "Name=tag:Name,Values=aws-loadmap-vpc" ¥
  --query "Vpcs[].[State,VpcId]"
```

```shell
$ aws ec2 describe-vpcs
```

```shell
$ aws ec2 create-vpc ¥
  --cidr-block 10.0.0.0/16 ¥
  --tag-specifications 'ResourceType=vpc, Tags=[{Key=Name, Value=aws-loadmap-vpc}]'
```
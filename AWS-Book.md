
[![](https://images-na.ssl-images-amazon.com/images/P/B09X9JVR7Q.09._PC__.jpg)](https://amazon.jp/dp/B09X9JVR7Q)

```shell
$ aws ec2 modify-subnet-attribute ¥
  --subnet-id ${SUBNETID1APUB} ¥
  --map-public-ip-on-launch
$ aws ec2 modify-subnet-attribute ¥
  --subnet-id ${SUBNETID1CPUB} ¥
  --map-public-ip-on-launch
```

```shell
$ aws ec2 associate-route-table ¥
  --subnet-id ${SUBNETID1APUB} ¥
  --route-table-id ${ROUTETBLID} ¥
$ aws ec2 associate-route-table ¥
  --subnet-id ${SUBNETID1CPUB} ¥
  --route-table-id ${ROUTETBLID} ¥
```

```shell
$ aws ec2 describe-route-tables ¥
  --filters "Name=route-table-id, Values=${ROUTETBLID}" ¥
  --query "RouteTables[].Routes" ¥
  --output table
```

```shell
$ aws ec2 create-route ¥
  --route-table-id ${ROUTETBLID} ¥
  --destination-cidr-block 0.0.0.0/0 ¥
  --gateway-id ${IGWYID}
```

```shell
$ aws ec2 describe-route-tables ¥
  --filters "Name=route-table-id, Values=${ROUTETBLID}" ¥
  --query "RouteTables[].Routes"
  --output table
```

```shell
$ aws ec2 create-route-table ¥
  --vpc-id ${VPCID} ¥
  --tag-specifications 'ResourceType=route-table, Tags=[{Key=Name, value=aws-loadmap-public-route-table}]'
```

```shell
$ aws ec2 attach-internet-gateway ¥
  --internet-gateway-id ${IGWYID} ¥
  --vpc-id ${VPCID}
```

```shell
$ aws ec2 describe-subnets ¥
  --filters "Name=vpc-id, Values=${VPCID}" ¥
  --query "Subnets[].[Tags.CidrBlock]"
```

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1c ¥
  --cidr-block 10.0.11.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-private-subnet-c'
```

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1a ¥
  --cidr-block 10.0.10.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-private-subnet-a'
```

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1c ¥
  --cidr-block 10.0.1.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-public-subnet-c'
```

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1a ¥
  --cidr-block 10.0.0.0/24 ¥
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-public-subnet-a}]'
```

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


## エラーメッセージへの対処：

1. permission denied
   * IAMロールやIAMポリシなどの設定を確認。
1. usage:
   * スペースの有無やスペルミスなどを確認。
1. 500
   * 権限の不足、時間経過による権限の揮発などがないか確認。

## 本書籍チュートリアルにて実施すること：

1. ネットワークの構築
1. サーバの構築
1. データベースの構築



[![](https://images-na.ssl-images-amazon.com/images/P/B09X9JVR7Q.09._PC__.jpg)](https://amazon.jp/dp/B09X9JVR7Q)

# 2.3 サーバの構築

## インスタンス

### 状態確認

```shell
$ aws ec2 describe-instance-status ¥
  --instance-ids ${INSTANCEID}
```

### インスタンスIDの確認

```shell
$ aws ec2 describe-instances ¥
  --filters "Name=tag:Name, Values=aws-loadmap-ec2-1" ¥
  --query "Reservations[].Instances[].InstanceId"
```

### 起動

```shell
$ aws ec2 run-instances ¥
  --image-id ami-0e3861265a3a335cc ¥
  --count 1
  --instance-type t3.micro ¥
  --security-group-ids ${SGRPID} ¥
  --subnet-id ${PUBSUBNETID} ¥
  --iam-instance-profile Name=aws-loadmap-ec2-instance-profile ¥
  --block-device-mappings "DeviceName=/dev/xvda,Ebs={VolumeSize=8, DeleteOnTermination=true, VolumeType=gp3}" ¥
  --tag-specifications "ResourceType=instance, Tags=[{Key=Name, Value=aws-loadmap-ec2-1}]"
  profile Name=aws-
```

### 最新の Amazon Linux2 の AMI ID の確認

```shell
$ aws ssm get-parameters ¥
  --names /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2 ¥
  --query "Parameters[].Value"
```

## インスタンスプロファイル

### 確認

```shell
$ aws iam get-instance-profile ¥
  --instance-profile-name aws-loadmap-ec2-instance-profile ¥
  --query "InstanceProfile.Roles[].[RoleName,AssumeRolePolicyDocument]"
```

### IAM ロール の 引渡し

```shell
$ aws iam add-role-to-instance-profile ¥
  --instance-profile-name aws-loadmap-ec2-instance-profile ¥
  --role-name aws-loadmap-ec2-role
```

### 作成

```shell
$ aws iam create-instance-profile ¥
  --instance-profile-name aws-loadmap-ec2-instance-profile
```

## IAM ロール

### 確認

```shell
$ aws iam list-attached-role-policies ¥
  --role-name aws-loadmap-ec2-role
```

### IAM ロール に 権限 を 設定

```shell
$ aws iam attach-role-policy ¥
  --role-name aws-loadmap-ec2-role ¥
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

### IAM ロール を IAM ポリシー から 作成

```shell
$ aws iam create-role ¥
  --role-name aws-loadmap-ec2-role ¥
  --assume-role-policy-document file://ec2-role-trust-policy.json
```

### IAM ポリシー プロファイルの作成

``ec2-role-trust-policy.json``
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## セキュリティグループ

### 確認

```shell
$ aws ec2 authorize-security-group-ingress ¥
  --group-id ${SGRPID} ¥
  --protocol tcp ¥
  --port 80 ¥
  --cidr ${読者のパブリックIP}/32
```

### 作成

```shell
$ aws ec2 create-security-group ¥
  --description "Security group for aws loadmap ec2" ¥
  --group-name "aws-loadmap-ec2-sg" ¥
  --vpc-id "${VPCID}" ¥
  --tag-specifications "ResourceType=security-group, Tags=[{Key=Name, Value=aws-loadmap-ec2-sg}]"
```


# 2.2 ネットワークの構築

## 5. パブリックサブネットへの設定

### EC2 起動時にパブリックIPアドレスを拾うよう設定

```shell
$ aws ec2 modify-subnet-attribute ¥
  --subnet-id ${SUBNETID1APUB} ¥
  --map-public-ip-on-launch
$ aws ec2 modify-subnet-attribute ¥
  --subnet-id ${SUBNETID1CPUB} ¥
  --map-public-ip-on-launch
```

### パブリックサブネットへルートテーブルをアタッチ

```shell
$ aws ec2 associate-route-table ¥
  --subnet-id ${SUBNETID1APUB} ¥
  --route-table-id ${ROUTETBLID} ¥
$ aws ec2 associate-route-table ¥
  --subnet-id ${SUBNETID1CPUB} ¥
  --route-table-id ${ROUTETBLID} ¥
```

## 4. ルートテーブル

### 確認 - ルート to インターネット

```shell
$ aws ec2 describe-route-tables ¥
  --filters "Name=route-table-id, Values=${ROUTETBLID}" ¥
  --query "RouteTables[].Routes" ¥
  --output table
```

### 作成 - ルート to インターネット

```shell
$ aws ec2 create-route ¥
  --route-table-id ${ROUTETBLID} ¥
  --destination-cidr-block 0.0.0.0/0 ¥
  --gateway-id ${IGWYID}
```

### 確認 - ルートテーブル

```shell
$ aws ec2 describe-route-tables ¥
  --filters "Name=route-table-id, Values=${ROUTETBLID}" ¥
  --query "RouteTables[].Routes"
  --output table
```

### 作成 - ルートテーブル

```shell
$ aws ec2 create-route-table ¥
  --vpc-id ${VPCID} ¥
  --tag-specifications 'ResourceType=route-table, Tags=[{Key=Name, value=aws-loadmap-public-route-table}]'
```

## 3. インターネットゲートウェイ

### VLC に 適用

```shell
$ aws ec2 attach-internet-gateway ¥
  --internet-gateway-id ${IGWYID} ¥
  --vpc-id ${VPCID}
```

### 作成

```shell
$ aws ec2 create-internet-gateway ¥
  --tag-specifications 'ResourceType=internet-gateway, Tags=[{Key=Name, Value=aws-loadmap-igw}]'
```

## 2. サブネット

### 確認

```shell
$ aws ec2 describe-subnets ¥
  --filters "Name=vpc-id, Values=${VPCID}" ¥
  --query "Subnets[].[Tags.CidrBlock]"
```

### 作成

#### プライベートサブネット on 1c

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1c 
  --cidr-block 10.0.11.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-private-subnet-c'
```

#### プライベートサブネット on 1a

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1a 
  --cidr-block 10.0.10.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-private-subnet-a'
```

#### パブリックサブネット on 1c

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1c ¥
  --cidr-block 10.0.1.0/24
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-public-subnet-c'
```

#### パブリックサブネット on 1a

```shell
$ aws ec2 create-subnet ¥
  --vpc-id ${VPCID} ¥
  --availability-zone ap-northeast-1a ¥
  --cidr-block 10.0.0.0/24 ¥
  --tag-specifications 'ResourceType=subnet, Tags=[{Key=Name, Value=aws-loadmap-public-subnet-a}]'
```

## 1. VPC

### 確認

```shell
$ aws ec2 describe-vpcs ¥
  --filters "Name=tag:Name,Values=aws-loadmap-vpc" ¥
  --query "Vpcs[].[State,VpcId]"
```

```shell
$ aws ec2 describe-vpcs
```

### 作成

```shell
$ aws ec2 create-vpc ¥
  --cidr-block 10.0.0.0/16 ¥
  --tag-specifications 'ResourceType=vpc, Tags=[{Key=Name, Value=aws-loadmap-vpc}]'
```


# 2.1 構築の基本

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


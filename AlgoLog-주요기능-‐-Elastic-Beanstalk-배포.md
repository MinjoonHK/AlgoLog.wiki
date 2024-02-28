
### 1. IAM 역할 만들기

```
1.Role탭 클릭

2.Create Role

3.Trusted Entity Type 에서 AWS Service 선택, Used Case 는 EC2 선택

4.Permissions Policy 에선 아래 3가지 추가
-AWSElasticBeanstalkWebTier
-AWSElasticBeanstalkWorkerTier
-AWSElasticBeanstalkMulticontainerDocke

5. 추후 다시 사용하기 위해 이름은 aws-elasticbeanstalk-ec2-role 로 지정
```

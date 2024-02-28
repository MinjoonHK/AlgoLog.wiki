
### 1. IAM 역할 만들기

```
1.Role탭 클릭

2.Create Role

3.Trusted Entity Type 에서 AWS Service 선택, Used Case 는 EC2 선택

4.Permissions Policy 에선 아래 3가지 추가
-AWSElasticBeanstalkWebTier
-AWSElasticBeanstalkWorkerTier
-AWSElasticBeanstalkMulticontainerDocker

5. 추후 다시 사용하기 위해 이름은 aws-elasticbeanstalk-ec2-role 로 지정
```

### 2. 두번째 IAM 역할 만들기

```
1. AWS Service 선택, Used Case 는 Elastic Beanstalk

2. Permissions Policy 에선 아래 2가지 추가
-AWSElasticBeanstalkEnhancedHealth
-AWSElasticBeanstalkService

3. 추후 다시 사용하기 위해 이름은 aws-elasticbeanstalk-service-role 로 지정

```

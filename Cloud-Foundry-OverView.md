## The Industry-Standard Cloud Platform
클라우드 플랫폼은 누구나 네트워크를 통해서 app 또는 service를 고작 몇분만에 세상 밖으로 나오게 해준다. app의 사용량이 많아짐에 따라서 cloud 기반으로 스케일을 조정하여 트래픽을 핸들링 할수 있고, 몇번의 조작으로 한달이상 걸릴 build-out과 migration 작업을 쉽고 빠르게 할수 있다. 클라우드 플랫폼은 IT의 다음 단계를 가리키고 있고, 이로인하여 기반이 되는 인프라에 대한 걱정없이 오로지 app과 data에 집중할수 있게 해준다.
<img src="https://docs.cloudfoundry.org/concepts/images/power-of-platform.png" />
모든 클라우드 플랫폼이 동일하게 만들어지진 않는다. 몇몇은 제한적인 언어와 프레임워크의 지원, 부족한 key app service들과 싱글 클라우드에 제한적인 배포가 이루어지고 있다. Cloud Foundry는 산업적인 표준이 되고 있으며, 오픈소스 플랫폼으로서 app의 배포와 실행을 당신의 인프라 혹은, AWS, vSphere, 혹은 OpenStack 같은 iaas에 가능하게 해준다. CF commercial 버전에서 Paas기반의 배포를 사용해볼수 있다. 이러한 플랫폼의 openness 와 확장성을 통해서 사용자들이 하나의 프레임워크와 app 서비스, 클라우드에만 막혀있지(집착?) 않게 된다.

Cloud Foundry는 누구든 cost를 줄이고, app을 위한 복잡한 인프라 설정을 해야하는 사람들에게 안성맞춤이다. 개발자들은 app의 코드를 전혀 고치지 않아도, Cloud Foundry를 통해서 쉽게 배포가 가능하다.

## How Cloud Foundry Works
유연하게 app들을 온라인상에서 제공하고 유지하려면, Cloud Foundry에는 다양한 subsystem들이 존재하여 특별한 기능을 제공한다.

### How the Cloud Balances Its Load
클라우드 밸런스는 최적화와 failure에 point에 대한 회복력을 가지기 위해 여러 머신들 위에서 이루어지며 3가지로 구성되어 있다.
1. **BOSH**는 VM을 생성하고, 배포하는 역할을 하며, 인프라 구조의 최상위, Cloud Foundry의 배포와 실행을 위해서 Cloud의 최상위에 있게된다. 이것을 설정하고 배포하기 위해서는, BOSH manifest를 따라서 하면된다.

2. Cloud Foundry는 **Cloud Controller**에 의해서 cloud VM에 올라가 있는 app과 다른 process들을 요구에 따라서 조절과 lifecycle을 관리한다.

3. **router**는 밖에서 부터 VM에서 돌아가는 app으로 들어오는 traffic을 route하고 일반적으로, 고객의 load-balancer와 같이 사용된다.

### How Apps Run Anywhere
Cloud Foundry는 두가지 타입의 VM으로 구성되어 있다. component VM은 플랫폼의 인프라로 이루어져 있으며, host VM은 host app이 서비스되기 위한 공간이다. CF와 같이 Diego system은 호스트되기 위한 app을 host VM들에게 전달해주고, 여러 상태에 적절히 유지되게 해준다. Diego는 이러한 역할을 수행하기 위해서 auction 알고리즘을 이용한다.

이러한 요구사항에 따라서, 여러 host VM은 똑같은 app의 인스턴스를 실행하고 있으며(아마도 ha, 즉 고도화를 위한 것이라고 생각) 이것은 app은 이동이 쉬어야 한다. Cloud Foundry는 app source code 자체를 VM들에 배포하고 있으며, VM은 단지 그것을 compile하고 local에서 실행만 시키면 된다. 이러한 과정에는 OS stack이란 것이 포함되어서 app은 이 위에서 실행이 되며, buildpack이라는 곳에 프로그래밍 언어, 라이브러리등 app이 서비스 되기위한 모든것을 포함하고 있다. 

VM으로 app이 전달되기 전에 Cloud Controller는 stages 단계를 거치게 되는데 여기서 stack, bulidpack, source cod를 조합하여 droplet이라는 VM이 압축을 풀고, 컴파일하고, 실행할수 있게 한다. 간단하게 standalone app 같은 경우에는 dynamic pointer 없이 droplet에 미리 컴파일된 것을 포함할수 있다. (source code, language, libraies같은 것들 대신에)

### How CF Organizes Users and Workspaces
클라우드 자원 접근 사용자들을 그룹화하기 위해서는, cloud Operator가 Orgs와 Spaces를 정의해주어서 Admin, 개발자 혹은 auditor 같은 사용자에게 적절한 설치와 권한을 배분해주어야 한다. User Authentication and Authorization(UAA) 서버는 이러한 접근 권한을 OAuth2 서비스에 따라서 사용자의 정보를 내부적으로 저장할수 있고, 외부적으로는 LDAP나 SAML을 통해서 연결이 되고 있다.

### Where CF Stores Resources
Cloud Foundry는 github를 통해서 source code, buildpacks, documentation, 그리고 다른 resource들을 version-control하고 있고, 플랫폼위에 올라가게 될 개발자들의 app, custom 설정, 그리고 다른 resource들 역시 github를 통해서 관리가 된다. 하지만 droplet같은 큰 사이즈의 바이너리 파일을 저장하기 위해서 cf는 내외부적으로 blobstore을 사용하여 유지하고 있으며, 공유를 위한 정보들을 임시적으로 저장하기 위해서 내부적으로 MySQL, Consul, etcd를 이용하고 있다.

### How CF Components Communicate
Cloud Foundry component들은 서로 메시지를 전달하기 위해서 내부적으로 http, https 프로토콜 혹은, NATS를 통해서 message를 직접적으로 주고 받을수가 있다. 

### How to Monitor and Analyze a CF Deployment
cloud가 동작함에 따라, cloud controller VM, router VM 그리고 app이 돌아가고 있는 다른 VM은 계속해서 log와 metric 정보를 계속해서 생성하고 있으며, Loggregator system은 이 구조화해서 모으고, 사용할수있는 형태로 Firehose에게 넘겨 준다. 모든 출력(앞에서 이야기한 log, metric등)은 Firehose를 통해서 사용하거나, 받아서 다른 방법으로 사용도 가능하다. (e.g nozzle을 이용해서 내부의 모니터링 시스템이나, 분석같은 것들) - [정확히는 Firehose를 통해서 nozzle 같은놈이 받아서 쓰는 것으로 보이는데...]

### Using Services with CF
일반적인 app은 DB혹은 third-party API같은 어떠한 서비스에 의존하게 되는데 이러한 서비스와 같이 묶여서 돌아가려면 개발자는 Cloud Controller에게 서비스 리스트를 제안하는 Service Broker를 작성하여서 서비스를 제공되어서 app이 그것을 사용할수 있게 해야한다. 

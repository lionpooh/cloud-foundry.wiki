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


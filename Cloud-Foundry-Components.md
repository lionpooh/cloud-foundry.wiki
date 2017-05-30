## Cloud Foundry Components

Cloud Foundry component들은 self-service application execution engine, application 배포와 lifecycle management를 위한 automation engine, 그리고 command line interface 기능과 배포를 쉽게 해주는 개발툴들을 제공해준다. 
Cloud Foundry는 open architecture를 지향하며 이러한 것들에는 framework를 추가하기 위한 buildpack mechanism이나, application serivce를 위한 인터페이스 그리고 cloud 제공 인터페이스가 포함된다.

<img src="http://docs.cloudfoundry.org/concepts/images/cf_architecture_block.png"/>

### Routing
**Router**는 Cloud Controller 혹은, hosted 되어 실행중인 Diego Cell위에서 돌아가고 있는 application에게 들어오는 traffic을 적절한 component 에게 넘겨주게 된다. 
Router는 주기적으로 Diego Bulletin Board System(BBS)에게 query를 날려서 어떤 cell에서 application이 올라가고 있는지 알수가 있고, 이러한 정보를 통해서 router는 cell VM의 ip address와 cell container들의 host-side의 port번호를 기반으로 routing table을 다시 계산한다. 

### Authentication
**OAuth2 Server (UAA) and Login Server**는 같이 identity management를 수행한다.

### App LifeCycle
* **Cloud Controller**는 application의 배포를 담당한다. Cloud Foundry에 app을 push하기 위해서는 cloud controller를 타겟으로 지정해야한다. 그러면 cloud controller는 CC-Bridge를 통해서 Diego Brain에게 application을 올리기 위한 Diego cell들을 구성하고, stage(준비)시킨다.
Diego architecture이전에는 Cloud Controller의 역할을 Droplet Execution Agent(DEA)가 담당하고 있었다.
Cloud Controller는 Orgs, spaces, user roles, services 그리고 이 밖의 기능을 유지시키고 있다.
* 


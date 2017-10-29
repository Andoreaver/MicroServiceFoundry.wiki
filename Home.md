Welcome to the MicroServiceFoundry wiki!

MicroServiceFounry is a declarative private elastic service using NodeJS and Jenkins that supports Micro-Service Provisioning Architecture in any cloud environment (Azure, AWS) or a on premise environment. It can dynamically create snap-dedicated endpoint for the user or tenant without the overhead of managing shared services. Private Elastic Snap Micro-Services can be set on time outs or events to minimize any potential vulnerabilities.

Using a micro service definition language (msdl) in json format, a commit to a Foundry Branch within the Repository will execute a Jenkins Build Pipeline that will deploy multiple services during the post build task process and invoke a PM2 (Advanced Node Process Manager) start/restart execution daemon where you can access a REST endpoint on demand using the particular port you have requested within the declaration without any code commits in the tenant source code repository. Only thing that will be committed is the msdl document to the source code repository to start execution of the Foundry.

In essence, one can make a provisioning request then on a successful call back, consume the endpoint in one single request flow without standing up any shared service platform.The elasticity and the dynamic nature of the micro-service provisioning creates an api that can support a robust semantic oriented architecture.

Candidate Architectures could leverage the msdl for an on demand elastic private micro services where the life cycle is synchronized only to the application session where each service call is privately bound to the particular begin point for user only security access without the use of tokens based on header allowances that allows a dedicated private endpoint for the user or tenant only. In addition, the private dedicated service can be set to time out and or be based on event rules.

Each Foundry branch will have its own source code repository separate from the Foundry Repository to separately test and develop the micro service definition language file before you commit the msdl.json to the Foundry branch which will align to a multi-tenant architecture for easier management.

The following msdl are simple examples of micro-services where each commit to a branch in the Foundry Repository will generate a rest endpoint in near real time:

**Toyota Car Micro Services** (msdl)

> {
  "Services": [
    {
      "id": 1,
      "name": "cars",
      "port": 9001,
      "data": { "vehicles": [ "Rav4", "4Runner", "Sequoia" ] }
    },
    {
      "id": 2,
      "name": "exterior",
      "port": 9002,
      "data": { "colors": [ "Red", "Green", "Blue" ] }
    }
  ]
}

1. http://52.14.104.9:9001
2. http://52.14.104.9:9002

**Volvo Car Micro Services** (msdl)

> {
  "Services": [
    {
      "id": 1,
      "name": "cars",
      "port": 9101,
      "data": { "vehicles": [ "XC60", "S60", "S40" ] }
    },
    {
      "id": 2,
      "name": "exterior",
      "port": 9102,
      "data": { "colors": [ "White", "Silver", "Black" ] }
    }
  ]
}

1. http://52.14.104.9:9101
2. http://52.14.104.9:9002

**Jenkins Build Pipelines**

Every Tenant will have their own pipeline and it's own build and post deployment processes. After a successful build, the post build task will invoke a PM2 Start or Restart process that instantiates a rest endpoint after a msdl commit to a Foundry Branch which could include clustering and reverse proxy options for the services.

![Jenkins Dashboard](https://github.com/Andoreaver/MicroServiceFoundry/blob/master/Jenkins.png)

![Jenkins Build Console Log](https://github.com/Andoreaver/MicroServiceFoundry/blob/master/build.png)

**Other Potential Use Cases**

In the future, this could potentially be used in an Ingestion Framework based on multi-tenant data architecture including uses to support any type of data lake, enterprise data hub or ELT processes. In theory, one could use a Ingestion Description Language based on json format to execute data provisioning.

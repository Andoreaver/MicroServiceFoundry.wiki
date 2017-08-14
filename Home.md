Welcome to the MicroServiceFoundry wiki!

MicroServiceFounry is a declarative private elastic services using NodeJS and Jenkins to support Micro-Service Provisioning Architecture.

Using a micro service definition language in json format, a commit to a Branch within the Repository will execute a Jenkins Build Pipeline that will deploy multiple services during the post build task process and invoke a PM2 (Advanced Node Process Manager) start/restart where you can access an REST endpoint on demand.


# Run and Debug Spring Boot Application in the multi module workspace or folder with multi projects
We need to have every setup under the top folder or workspace level to run and debug individual application.
Consider there is a workspace or project folder named `ecomm` with `order` and `payment` under it.
    `ecomm` ->
        | `order-service`
        | `payment-service`
I want to run/debug the `order` app inside VS Code, I can either `Add Configuration` in the `Run and Debug` or manually
add the `configuration` to the `.vscode/launch.json` file, `Add Configuration` also ends up adding the `configuration`
in the same file. To run/debug the `order-service` app, the `.vscode/launch.json` should look like this if we save all the
environment variables in the `.env` file under the root of workspace:
```
{
  "configurations": [
    {
      "type": "java",
      "name": "Order Service",
      "request": "launch",
      // the fully qualified class annotated with `SpringBootApplication`
      "mainClass": "io.dev.OrderApp",
      "projectName": "order-service",
      // "args": ["--spring.profiles.active=test"]
      "envFile": "${workspaceFolder}/.env"
    }
  ]
}

```
The `.env` file should be in the `.gitignore`, the content is in the format of 
```
ENV_NAME1=value1
ENV_NAME2=value2
...
```
We can also have all the environment variables configured in the `.vscode/launch.json` file
```
{
  "configurations": [
    {
      "type": "java",
      "name": "Order Service",
      "request": "launch",
      // the fully qualified class annotated with `SpringBootApplication`
      "mainClass": "io.dev.OrderApp",
      "projectName": "order-service",
      // "args": ["--spring.profiles.active=test"]
      "env": {
        "ENV_NAME1": "value1",
        "ENV_NAME2": "value"
      },
    }
  ]
}

```
Once either the setup is done, we can run or debug the `order-service` from the `Run And Debug` window.


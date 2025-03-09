# Azure Container Apps - Resources  
The following commands can be used as a reference for the prior chapter  

1. We first need to create the Azure Container App environment  

`az containerapp env create --name "phpapp-env" --resource-group "app-grp" --location "North Europe"`  

2. Then we can create the Azure Container app  

`az containerapp create --name "phpapp-service" --resource-group "app-grp" --environment "phpapp-env" --image "appregistry34000.azurecr.io/phpapp" --target-port 80 --ingress 'external' --registry-server appregistry34000.azurecr.io --query properties.configuration.ingress.fqdn `  
Welcome to the azure wiki!

To deploy container using azure web app services

    1  az group create --name shellresourcegrp
    2  az group create --name shellresourcegrp --location eastus2
    3  az appservice plan create --name shellappserviceplan --resource-group shellresourcegrp --sku S1 --is-linux
    4  az webapp create --resource-group shellresourcegrp --plan shellappserviceplan --name shellappcontainer --deployment-container-image-name microsoft/azure-appservices-go-quickstart

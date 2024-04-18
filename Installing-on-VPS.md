Below are the installation instructions on a VPS running under Ubuntu 22.04 with at least 512MB of RAM and one CPU.

We are going to use Apache as a web server and MongoDB Atlas free tier. The free tier provides 512MB of storage which is largely enough for our use case. If you need more storage, you can choose another plan or use your own MongoDB server.

## Prerequisites

1. Install [git](https://github.com/git-guides/install-git):
```shell
sudo apt update
sudo apt install git
```
2. Install [Node.js](https://github.com/nodesource/distributions/blob/master/README.md#debinstall):
```shell
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - &&\
sudo apt install -y nodejs
```
3. Install Apache server:
    ```shell
    sudo apt update
    sudo apt install apache2
    ```
    After letting the command run and all required packages are installed, test it out by typing in the IP address of the VPS on a web browser.
4. Create and configure MongoDB Atlas account:
  1. Create a an account or login to [MongoDB Atlas](https://account.mongodb.com/account/login)
  2. Fill out the forms and click on **Finish**
  3. Choose **M0 Free**
  4. You can change the name of the cluster or leave **Cluster0**
  5. Choose the **Provider** (AWS, Google Cloud or Azure)
  6. Choose the **Region**
  7. Click on **Create Deployment**
  8. Set **admin** as database username and save the generated password somewhere safe. You will need it later. Then, click on **Create Database User**.
  9. Click on **Choose a Connection Method** and select Node.js as **Driver**. Copy the connection string somewhere safe. We will need it later. The connection string looks like this: 
      ```
      mongodb+srv://admin:PASSWORD@cluster0.xxxxxxx.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
      ```
  10. Click on **Review setup steps** then on **Done**.
  11. On the left panel under **Security**, click on **Network Access**. Then, click on **ADD IP ADDRESS**. Then in **Access List Entry**, enter the IP address of the VPS to allow the VPS accessing MongoDB Atlas server. Finally, click on **Confirm**.

## Instructions

TODO
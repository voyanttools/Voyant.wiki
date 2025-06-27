# Eclipse Workspace Setup

### Prerequisites

- [Git](https://git-scm.com/downloads) is installed

## Downloads ##

### Eclipse ###

1. Download the [Eclipse Installer](https://www.eclipse.org/downloads/packages/) and run it.
2. Select the Eclipse IDE for Java Developers and install it (including the Java VM).

![image](https://github.com/user-attachments/assets/7621441c-7e87-4c1c-9fb5-cc4b55186664)

## Eclipse Setup ##

### Workspace ###

1. When launching Eclipse for the first time, you'll be prompted to select/create a workspace directory. We'll refer to this directory as `[WORKSPACE]` in later instructions.

![image](https://github.com/user-attachments/assets/eb8b8ae2-cd20-494b-b21a-b82b22d91c8b)

### Apache Tomcat ###

1. Open the Server Runtime Environments (`Window > Preferences > Server > Runtime Environments`) and `Add` an Apache Tomcat 9 instance. 

![image](https://github.com/user-attachments/assets/bd75a285-bd00-440e-b9c6-7c28a935af13)

2. Use `Download and Install` to get the appropriate Tomcat distribution and install it to the directory of your choice, then click `Finish`.

![image](https://github.com/user-attachments/assets/4725f28a-9ffb-4af6-842a-62994183d515)

### Import Project ###

1. Open the Git project import (`File > Import > Git > Projects from Git (with smart import)`), and select GitHub as the repository source.
2. Search for `voyant`, and select the `voyanttools/Voyant` repository.

![image](https://github.com/user-attachments/assets/c9962e4c-ec37-43e7-8838-5599c252151f)

3. Click `Next` and then use your `[WORKSPACE]` directory from earlier as the destination.

![image](https://github.com/user-attachments/assets/8feb263b-2be3-45a8-a0d8-7fb9df5bafdf)

4. Click `Finish` and the project will be imported. This could take awhile as many software dependencies also need to be downloaded.

### Create Server ###

1. Create a new Server (`File > New > Other > Server`).
2. Choose `Apache Tomcat v9.0` as the server type. The server runtime environment should be pre-populated with our previously created Apache Tomcat installation. Click `Next`.

![image](https://github.com/user-attachments/assets/d8bb1e6b-b447-429f-b52d-708877c04f2b)

3. Finally, `Add` the Voyant resource so that it appears in the Configured column, then click `Finish`.

![image](https://github.com/user-attachments/assets/76f937c5-678d-4a45-bd01-f1246ecc249d)

4. Your `Project Explorer` should now look similar to the following:

![image](https://github.com/user-attachments/assets/9544416a-6429-44b9-acd8-b63ec6d9223d)

5. Start the server by selecting it in the `Servers` tab and clicking the green play icon.

![image](https://github.com/user-attachments/assets/c7ef99e0-459a-4c55-9ad2-f0bac561e508)

6. Once the server has started, you should be able to view your local installation of Voyant running at: [http://localhost:8080/Voyant/](http://localhost:8080/Voyant/)

## JavaScript Development ##

1. You are now prepared to make changes to the frontend of Voyant Tools.

2. Once you've edited a JavaScript file, you must run `JSCacher` (a bundler and compiler) for your changes to be visible.

![image](https://github.com/user-attachments/assets/38880ce1-59b1-4335-b00a-77857fb5a47f)

3. If you're adding a new file (instead of editing an existing one), you must create an entry for the file in [voyant-js.txt](https://github.com/voyanttools/Voyant/blob/master/src/main/resources/org/voyanttools/voyant/voyant-js.txt). Otherwise `JSCacher` will not be aware of it.


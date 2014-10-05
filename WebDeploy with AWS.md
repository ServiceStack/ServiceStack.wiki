### Deploying multiple ASP.NET Websites to AWS with WebDeploy

We've [previously discussed](](https://github.com/ServiceStack/ServiceStack/wiki/Deploy-Multiple-Sites-to-single-AWS-Instance#why-deploy-multiple-sites-to-a-single-aws-instance)) the cost and automation benefits of **deploying multiple websites to a single AWS instance** using [TeamCity and Octopus Deploy](https://github.com/ServiceStack/ServiceStack/wiki/Deploy-Multiple-Sites-to-single-AWS-Instance) which is a great combination for managing production website deployments, taking advantage of the automation capabilities of TeamCity and the release management features of Octopus Deploy. 

There's an even simpler option for deploying multiple ASP.NET Websites to a single AWS instance which can be initiated directly from within VS.NET (i.e. without needing any external TeamCity and OctopusDeploy services) by using VS.NET's built-in **Web Deploy** tool. In this tutorial we'll walkthrough 2 different approaches for deploying websites using either VS.NET's **Publish Web Deploy wizard** or alternatively using a **Grunt Task** which is better suited for deploying Single Page Apps requiring any necessary pre and post processing packaging and deployment steps.

## Setting up the instance

For a concrete example, we're going to be using an [AWS EC2 instance](http://aws.amazon.com/ec2/) running Windows Server 2012 with IIS installed. To enable Web Deploy, a package needs to be installed on the server so you will need a few things to get started.

-   Remote access to the instance
-   [Web platform installer](http://www.microsoft.com/web/downloads/platform.aspx)
-   An IIS application to deploy too

By default, you should have remote access to your EC2 instance, however, if you don’t, you will need to add an inbound network rule to the security group that your instance is running under:

![RDP port](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/open-aws-ports-1.png)

This can be done by locating your instance in AWS, and clicking on the currently assigned security group:

![View security group](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/aws-security-group.png)

While here, you will also need to add a new security rule for Web Deploy to work. It uses port **8172** by default. 

![WebDeploy and HTTP/S ports](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/open-aws-ports-2.png)

> It is good practice to restrict inbound ports to RDP and other ports related to administrative tasks to a subnet or even specific IP address to improve security. See AWS's "[Recommended Network ACL Rules for Your VPC](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Appendix_NACLs.html)"

If you are missing HTTP and HTTPS, ensure these have been added as well.

Now we can remote into your instance via RDP. [Amazon has some detailed documentation](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/connecting_to_windows_instance.html) about how to go about this, but basically you will need the address of the server, username and password.

Once connected, you’ll want to copy across the Web Platform Installer to enable the Web Deploy feature to work on IIS. Run the web platform installer and search up the top right for **Web Deploy** and one of the results should be **Web Deploy 3.5 for Hosting Servers**. 

![Install web deploy hosting](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/install-webdeploy-hosting.png)

Click **Add** and then **Install** at the bottom right.

Once installed, we now have to create an IIS web site as our deployment target.

![Create IIS application](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/create-iis-application.png)

Open the IIS Manager, right click on **Sites**, select **Add Website...** and provide the appropriate information for your web site such as the domain name. Record the name of your website as we will need this later.
 
## Deploy using Publish from Visual Studio

With the remote server setup to accept Web Deployed applications, we can create an application to deploy. For this example, we are going to use the **ServiceStack ASP.NET with Bootstrap** template from [ServiceStackVS](https://github.com/ServiceStack/ServiceStack/wiki/Creating-your-first-project). This will create a simple HelloWorld application that we can use to test our deployment.

![Bootstrap template selection](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/bootstrap-app-template-select.png)
 
Once created, we can use the Visual Studio publish wizard by right-clicking on the main project at the top and selecting `Publish...`:

![Create publish profile](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/publish-wizard-1.png)
 
At the first screen, select a **Custom** publish target and give your profile a name like **AWS**:

![Name publish profile](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/publish-name-profile.png)
 
The next screen will require your EC2 **Public DNS** name that can be obtained via the AWS management portal for your instance. Also, the site name we created earlier needs to match. You will also be required to provide a username and password of an account that has sufficient permissions to publish your application. 

> An administration account has sufficient permissions, alternatively, there is an article on **[Installing and Configuring Web Deploy on IIS 8](http://www.iis.net/learn/install/installing-publishing-technologies/installing-and-configuring-web-deploy-on-iis-80-or-later)** that explains this in the section titled **Configuring a Site for Delegated Non-Administrator Deployment**.

![Web deploy profile settings](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/publish-wizard-2.png)

>You may get the following warning about certificate presented by the server, if you haven’t setup the server with the appropriate certificates you can still continue.
> ![Certificate warning](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/publish-cert-warning.png)
 
Once **Publish** has started, this will build your application and push the files using Web Deploy.
The first deployment might take some time due to having to copy all files required by the application to run, but subsequent copies only update the files that are different, making this a very quick way to update and present the progress of an application on a development server.

![Publish wizard demo](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/webdeploy_bootstrap.gif)

## Deploy using Grunt

Although the Publish wizard is a great tool, by default, it doesn't work well with single page applications like AngularJS where the client side of the application that requires pre/post processing of client side scripts and assets. Another way to publish still using Web Deploy (msdeploy) is by using a Grunt task. The Grunt task simply wraps msdeploy ([base on grunt-msdeploy written by Jack Davis](https://www.npmjs.org/~mrjackdavis)). If we create a new project using the **AngularJS App (beta)** template from ServiceStackVS, we can modify what is already there very quickly to get our application to deploy to our AWS instance.
 
Once the prject is created, we will fill out the same details given to the Publish wizard, but in a configuration file located at `/wwwroot_build/publish/config.json`. By default, it has placeholder values shown below:

    {
        "iisApp": "ExampleAngularJSApp1",
        "serverAddress": "deploy-server.example.com",
        "userName": "{WebDeployUserName}",
        "password" : "{WebDeployPassword}"
    }

Where the `iisApp` value is the name of your project. Below is the filled in example details as shown in the publish wizard:

    {
        "iisApp": "ExampleApplication",
        "serverAddress": "ec2-XXX-XXX-XXX-XXX.ap-southeast-2.compute.amazonaws.com",
        "userName": "Administrator",
        "password" : "MyPassword123"
    }

Once filled in, we can run the provided tasks 2 and 3 to package our application and task 4 to deploy it. If you are running Visual Studio 2013 and have the Task Runner Explorer extension installed, these Grunt tasks can be very simply from the extension’s UI:

![](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/webdeploy_angular_app.gif)

Even though by using Github's default Visual Studio .gitignore the config will not turn up in source control, it is a good idea to not store passwords in clear text. An easy way to store them encrypted and still use the same workflow would be to use grunt to create the encrypted password initially. To do this, we will need a couple of things.

1. [grunt-prompt](https://github.com/dylang/grunt-prompt) - To handle collecting the password from the command prompt
2. encrypt/decrypt functions
3. Update the msdeploy config to resolve the password from a function

An example grunt-prompt config to collect the password would be.

    prompt: {
            msdeployPassword: {
                options: {
                    questions: [
                        {
                            config: 'temp.msdeployPassword', // arbitray name or config for any other grunt task
                            type: 'password',
                            message: 'Enter msdeploy password'
                        }
                    ]
                }
            }
        }

We would also need encryption/decryption functions and need to save the collected password to our publish/config.json.

    //From https://gist.github.com/csanz/1181250
    function encrypt(text) {
        var cipher = crypto.createCipher('aes-256-cbc', 'yourKey');
        var crypted = cipher.update(text, 'utf8', 'hex');
        crypted += cipher.final('hex');
        return crypted;
    }
 
    function decrypt(text) {
        var decipher = crypto.createDecipher('aes-256-cbc', 'yourKey');
        var dec = decipher.update(text, 'hex', 'utf8');
        dec += decipher.final('utf8');
        return dec;
    }

> The functions above use the key 'yourKey', this should be changed and even resolved from an external file for better security.

The following code could be used to save the grunt-prompt collected password to the existing settings.

    grunt.registerTask('encrypt-password', function () {
        var outputFileName = './wwwroot_build/publish/config.json';
        var readConfig = require(outputFileName);
        readConfig.password = encrypt(grunt.config('temp.msdeployPassword'));
        console.log(JSON.stringify(readConfig));
        fs.writeFileSync(outputFileName, JSON.stringify(readConfig,null,4), 'utf8', function (err) {
            if (err) {
                console.log(err);
            } else {
                console.log("JSON saved to " + outputFileName);
            }
        });
    });

The prompt and encrypt could be used together to collect and stored the password by registering the following task.

    grunt.registerTask('create-msdeploy-password', ['prompt:msdeployPassword', 'encrypt-password']);

The 'push' task of the msdeploy config now needs to be updated to decrypt the password when the task is above to run.

    push: {
        options: {
            verb: 'sync',
            allowUntrusted: 'true',
            source: {
                'package': path.resolve('./webdeploy.zip')
            },
            dest: {
                iisApp: config.iisApp,
                wmsvc: config.serverAddress,
                UserName: config.userName,
                Password: function () {
                        return decrypt(config.password);
                }
            }
        }
    }
### Bundling ###
This template is also taking care of optimizations like CSS and JS minification in the packaging steps. Package of the server files and client files separately enable us to update and deploy an optimized client side version of our application quickly as only our client side resources will have to be updated: 

![](https://github.com/ServiceStack/Assets/raw/master/img/wikis/web-deploy/webdeploy_angular_app1.gif)
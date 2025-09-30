**README instructions on how to configure an EC2 with teardown instructions:**



*Configuring an EC2 instance:*



1. On your AWS Console, in the left-hand pane, check for network \& security. Once there, click the first option, labeled "Security Groups." 
2. Inside this group, on the upper right-hand side, click the orange sign that says "create security group. When you're in, name your group. Copy that same name into your description, under that, keep your VPC as the default.
3. Under that, in the Inbound rules section, add rules. For type, pick the HTTP option. Once that is clicked, the port range automatically switches to Port 80. In the column named source, choose the option IPv4, which should change your CIDR block to a 0.0.0.0/0 address. This will allow all IP addresses to access your instance. Please disregard the outbound rules. At the bottom right-hand side, click "Create Security Group" once done. 	
4. Now go back to the top left-hand side of your console next to the hamburger lines. Click EC2, then, on the left-hand pane, click "Instances." Once on the upper right-hand side, click the orange sign that says "Launch Instance." Name your instance (either a new name or the same name as your security group is fine). Next, for AMI, leave it as is; for example, typing the default given is also fine. 
5. Under the key pair, you can choose "proceed without a key pair" for now. In the network security settings under Firewall, click "Select Existing Security Group." Now choose the security group you created before. For the configured storage, you can leave it as is.
6. In the advanced details settings, scroll to the bottom where it says "user data." Copy and paste the EC2 start-up script that is provided by Theo's GitHub repository. Once that is done, you can click the orange sign on the right-hand side to launch the instance. 
7. Once the instance finishes up initializing, you can click the blue highlighted column named Instance ID, and the instance should start with a "i-0...." When you enter the page, copy the public DNS. Next, open a new, separate window in your browser, then type your public DNS into the URL bar. It should start like this "http://ec2-..." When the page loads, you should see your  instance as a webpage saying "samurai katana" 



*Teardown Instructions:*



1. In your AWS console, on the upper left-hand side, click EC2, then click instances. On that page, select your running EC2, then on the upper right-hand side, click "instance state", click "stop instance", and shut down your EC2. 	
2. Next, once your instance shows that it stopped, you can re-click on the instance state and click the "terminate (delete) instance" option. 

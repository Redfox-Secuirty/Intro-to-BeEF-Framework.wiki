Hey everyone, in this blog, we will be discussing about [BeEF](https://beefproject.com/), which is short for The Browser Exploitation Framework, and some attacks that can be performed using the framework. BeEF is a penetration testing tool that focuses on the web browser. It is designed to perform client-side attacks, specifically targeting web browsers. It’s an open-source project which started in 2006 and is being maintained.

# **Setting Up BeEF Framework**

In Kali Linux, the installation process is easier when compared to other Linux distros as there is a package in Kali’s repositories. We’ll be proceeding with the Kali Linux installation.

We can directly install the package along with its dependencies with the following command:

`sudo apt install beef-xss`

Or if using the root account:

`apt install beef-xss`

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/632814c2-4619-4812-bdb9-2dc9044b3955)

Use the following command for starting BeEF:

`beef-xss`

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/1b420c0b-a5b6-48be-872e-d2d1dd01b261)

You will be asked to change password when running it for the first time.

When you arrive on the BeEF web server (http://127.0.0.1:3000/ui/panel by default), you will see a login page where you have to enter your newly created creds.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/1e912b4a-1c49-436c-b70c-4d599131ed4f)

After successful authentication, we will be redirected to the home page, which should look similar to the screenshot below.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/0e273937-07c2-4a7d-8e2a-1d5454bd6f31)

Now, we can open the link to the basic demo page (http://127.0.0.1/demos/basic.html) on the Getting Started section on a new window to demonstrate a hooked client.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/a9027740-b42f-4a5e-97ed-de864d66f330)

On the home UI panel, observe that a new online browser has been added to the hooked browsers section.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/f7625859-7327-40f8-8730-c817d4c6f4b4)

The new browser window has been hooked and now we can proceed to performing basic information gathering and different types of attacks.

## **Information Gathering**

On selecting the hooked browser on the left pane, we can see a details tab, which contains information which BeEF automatically gathers when the browser is hooked. This information includes browser name and version, the User Agent, any installed plugins, OS architecture, and more.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/d0e03540-3e90-41cd-aa5a-6e0df09fdd64)

We can also fingerprint the browser using [FingerPrintjs2](https://github.com/Valve/fingerprintjs2). To do this, navigate to the Commands tab > Browser > Fingerprint Browser. The navigation window should look similar to the screenshot below.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/8a23d2c9-68c5-4833-bcc4-513c28114eb8)

Clicking on the execute button on the bottom right runs the script and a new label with the command number should be displayed under the module results history, which contains the results of the script. These results are similar to the ones ran by BeEF automatically when a browser gets hooked.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/047963ce-19dc-4f22-8a93-03eb7fa272b2)

## **Phishing**

Phishing attacks can also be performed with BeEF. To perform a basic phishing attack, navigate to Commands > Social Engineering > Pretty Theft on the home UI of BeEF. There are multiple dialog types like Facebook, LinkedIn, YouTube, among others.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/f00fc885-dfbe-4609-8eba-efa418b5f800)

Click on the Execute button.

This will cause a fake Facebook session timeout page to be drawn over the webpage, asking for user credentials.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/43a86563-5ca3-4d0f-ae17-f6f2f753abff)

An unsuspecting user may enter their credentials, which will be captured by BeEF. We’ll test this out by entering some random credentials and clicking on the “Log In” button. The credentials should now be visible on the “Command results” column.

![image](https://github.com/Redfox-Secuirty/Intro-to-BeEF-Framework/assets/173128884/c1b068dc-a638-4d8e-8888-f1a82afbb122)

We have successfully captured the user’s Facebook credentials.

While this technique has been demonstrated in this blog with the simulated victim on the same system and doesn’t seem dangerous, these techniques are a proof of concept that can be realized on the public internet as well. For using BeEF’s functionality on the public internet, it’s better to have a domain/static IP to connect back to. An example would BeEF running on an Amazon EC2 instance with the specific ports allowed through the firewall. Cross-Site Scripting (XSS) is still a relevant attack vector today and websites that are vulnerable to stored XSS can be a great point of injection for BeEF’s hooking scripts. When a normal user visits the webpage containing the hooking script, BeEF hooks their browser, allowing the attacker to perform phishing attacks like the one we saw earlier.

We’ll be covering more things hacking in our upcoming blogs. Till then, stay safe and hack responsibly.

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“
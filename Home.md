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

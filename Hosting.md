To achieve our design ideals of a simple but effective build, we needed to make our content easily accessible to all potential users. We accomplished this task by creating a catchy and relevant domain name: ineedaherotosave.me  
  
# Hosting  
  
## GitHub Pages  
All content on the website was at one point hosted on GitHub Pages. The website is based out of a repository following the GitHub pages naming system (krkimery.github.io). This automatically allows all of the content to be accessed using the repo's name as the URL. This is a feature GitHub affords to each of its users. Simply create a repository with the name: _username.github.io_ and your repository will be accessible via the URL: username.github.io.   
  
  
The downside of this feature of GitHub is that the only way for users to access the content is by remembering the difficult repository naming system. To allow our users to access our site without having to remember the complicated repo name we claimed a domain name (ineedaherotosave.me) using namecheap.com. Using their free DNS service , we pointed our newly claimed domain name at the IP address of our repo.  
  
  
Now, visitors to the site can access it via the repo name (krkimery.github.io) or via the memorable domain name acquired from namecheap (ineedaherotosave.me). This simple URL follows are design ideals of simple, elegant, simplicity. 
  
  
![Hosting Diagram](https://github.com/krkimery/krkimery.github.io/blob/master/wiki/Hosting%20Diagram.jpg)  
_Image 1: With a domain name from Namcheap.com, users can either access the website through the github repo name or via the ineedaherotosave.me domain._  
  
Both methods ultimately access the same content. Importantly, despite the existence of the ineedaherotosave.me domain name, the name of the repo still accesses the content of the site. Both methods are  viable, however the ineedaherotosave.me is memorable, short, and effective. 
  
  
## DigitalOcean  
As our project grew and developed, so too did our hosting needs. With the added functionality of Flask, our project could no longer be hosted simply on GitHub pages. Flask requires a web app to be run on a machine with a particular suite of software and packages pre-installed. Enter [DigitalOcean](https://www.digitalocean.com/).  
  
DigitalOcean is a cloud infrastructure provider. Developers can buy access to a virtual machine that is fully-customized to their needs. From the start, the developer can select which operating system to run on the dedicated servers as well as any hardware/storage needs for their projects. These services are provided at a subscription cost to the developers. Thankfully, GitHub offers educational discounts to students who use their service and these discounts extend out to other services, DigitalOcean included.  
  
The physical machine that you have just purchased access to exists within one of DigitalOcean's many data centers worldwide. For latency purposes, you can select a data center closer to your developers or your end users. We elected to use a machine within DigitalOcean's New York data center. However, this distance forces all development on the project to be done remotely.  
  
The DigitalOcean machines are set up with Secure Shell (SSH) for remote access. SSh is a cryptographic networking tool for securely operating computer systems over unsecured networks. The user (SSH client) is connected to the machine (SSH server) securely, allowing command-line use and remote execution. This powerful tool is potentially exploited by nefarious actors however. If someone with ill-intentions can SSH into your machine they may gain root access to the system. If your system is simply password protected it is vulnerable to brute-force or more clever methods of unwanted access. To remedy this, it is recommended to only allow SSH access if the client is using a known SSH key. These keys consist of a public and private pair of random junk-data that is unique and secure. Through a series of algorithms these keys are generated, and a person's private key, which is not shared, can verify their identity and allow them access.  
  
Now that we have a secure way of remotely accessing our server, we are able to install all of the packages and tools we need to make ineedaherotosave.me a reality. First, Apache HTTP Server is installed via command line. Apache is the world's most used web server software and it provides the various protocols and support that is vital to most web projects. Next we install the Web Server Gateway Interface (WSGI), which is a specification for interface between servers and web apps written in the Python programming language. This allows us to implement Flask (a python add on) functionality into our project. From this point we are able to set up and create a virtual environment on which to run our web application.  
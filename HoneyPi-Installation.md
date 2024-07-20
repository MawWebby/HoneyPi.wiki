<h1> Please use the following instructions to install HoneyPi on your network securely!</h1>
<h2> Method 1: Recommended Method </h2>
<p> 1. Login to your Router </p>
<p> 2. Install the supported HoneyPi Router package provided in A FUTURE REPOSITORY </p>
<p> 3. Install HoneyPi onto a Linux system by running THIS COMMAND </p>
<p> 4. That's it! You will now receive full IP blocking support automatically! </p>

</br>
<h2> Method 2: Supported Method </h2>
<p> 1. Login to your Router </p>
<p> 2. Create a separate LAN address by adding a new switch and DHCP Server onto the Router (ADD MORE LATER).</p>
<p>    - This is necessary to prevent any type of attack on your router. </p>
<p> 3. Port Forward port 22 from the WAN interface to the HoneyPi device </p>
<p> 4. Install HoneyPi onto a Linux system by running THIS COMMAND <p>
<p> 5. That's it! If there is not a router plugin for your router, please suggest it by creating a new topic in discussions!</p>
<p> NOTICE: Automatic IP blocking will not be supported by this method! Instead, an API key will be generated that can be used later. </p>

</br>
<h2> Method 3: Not Supported Method </h2>
<p> 1. Login to your Router </p>
<p> 2. Create a separate LAN address by adding a new switch and DHCP Server onto the Router (ADD MORE LATER).</p>
<p>    - This is necessary to prevent any type of attack on your router. </p>
<p> 3. Port Forward port 22 from the WAN interface to the HoneyPi device </p>
<p> 4. Clone this repository onto the HoneyPi. </p>
<p> 5. Install Docker </p>
<p> 6. Run the DockerFile located in MainDocker </p>
<p> 7. Use the docker-compose.yml file to run the docker containers. </p>
<p> NOTICE: Automatic IP blocking will not be supported by this method! Instead, an API key will be generated that can be used later. </p>
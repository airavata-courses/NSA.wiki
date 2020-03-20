# To create VMs on Jetstream
- Login to Horizon:
    - IU: https://iu.jetstream-cloud.org/dashboard
    - TACC: https://tacc.jetstream-cloud.org/dashboard
    - Domain: TACC
    - User Name: your TACC username
    - Password: your TACC password

- Create a network
    - Click on `Project/Network/Network Topology/Create Network`
    - Enter a network name and a subnet name in order to create a network.
    - Use `Create Router` to create a router
    - Make sure that the router is public under the `External Network` dropdown.
    - Click `Add Interface`.
    - Create a key pair.
    - Download the `.pem` file.

- Create an instance
    - Using `create instance`
    - Select a JS-API Ubuntu Image
    - Select m2.medium flavor machine with 16 GB of RAM
    - Attach it to the network that you created in the previous steps.

- Allocate a public floating IP address to the instance from the pool of your network.

- Login in to your instance using the following command:
   `ssh -i <path_to_file>.pem ubuntu@<floating_ip>`
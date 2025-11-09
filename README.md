# 🛡️ Wazuh Deployment & Real-Time Log Monitoring 

## 📘 Overview
This project demonstrates how to **deploy and configure Wazuh**, an open-source Security Information and Event Management (SIEM) system, on a **VirtualBox environment**.  
The setup includes deploying the Wazuh server, connecting end-device agents, configuring real-time monitoring, and integrating network monitoring tools like **Suricata**.

---

## 🚀 Step-by-Step Implementation

###  Step 1: Deploy the Wazuh Server
1. Deploy the Wazuh server using the official OVA file or ISO in VirtualBox.
2. Check the server IP address:
   ```bash
   ip a
3. Access the Wazuh dashboard in your browser:
   
       https://<server-ip>
4. If the dashboard doesn’t load, restart essential Wazuh services:
 
        sudo systemctl restart wazuh-manager
        sudo systemctl restart wazuh-dashboard
        sudo systemctl restart wazuh-indexer
###  Step 2: Configure Real-Time Log Monitoring

1.Edit the Wazuh configuration file:

    sudo nano /var/ossec/etc/ossec.conf

2.Enable real-time monitoring, alerts, and log collection.

Save the file and restart the manager:

       sudo systemctl restart wazuh-manager

###  Step 3: Deploy a New Agent

1. Open the Wazuh dashboard:
 
         https://<server-ip>

2.Navigate to Agents → Deploy new agent.

3.Select the agent OS (Windows/Linux/macOS).

4.Copy and run the installation command on the end-device.

5.Wait for the agent to appear in the Wazuh dashboard.

### Step 4: Configure the Agent (ossec.conf)

1.On the agent system, open:(Windows)

      C:\Program Files (x86)\ossec-agent\ossec.conf

1.On the agent system,open:(Linux)

     sudo nano /var/ossec/bin/ossec.conf

2.Update:

Wazuh server IP address

Real-time scan interval (e.g., 10 seconds instead of 4096)

Enable log collection (yes)

Save changes and restart the Wazuh agent service.



        

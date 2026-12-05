---
url: 'https://docs.workato.com/en/on-prem/groups/add-agent/docker.md'
description: >-
  Deploy a Workato on-prem agent using a Docker image, from retrieving the agent
  to running it in your on-prem group.
---

# Deploy an on-prem agent using a Docker image

Complete the following steps to deploy an on-prem agent using a Docker image:

> **PREREQUISITES**
> 
> You must complete the following prerequisites to deploy an on-prem agent using a Docker image:
> 
> - [Create an on-prem group](/en/on-prem/groups/create-group).
> - Ensure that Docker is installed on your machine.

1. Sign in to your Workato account.
   
2. Go to **Tools > On-prem groups** and select the group where you plan to add an agent.
   
3. Click **Add agent**.
   
4. Provide a descriptive agent name in the **Agent name** field, and use the **Operating system** drop-down menu to select **Docker**.
   
   ![Choose OS](/assets/select-docker.DyZMu7-1.png)_Choose OS_
   
5. Click **Next**.
   
6. Copy the Docker pull command provided by Workato and run it in your terminal to pull the Docker image from the repository.
   
   ![Pull Docker](/assets/docker-pull.DxKXF5dL.png)_Pull Docker image_
   
7. Return to Workato and click **Next**.
   
8. Copy the **Activation command** provided by Workato and run it in your terminal. Running this command automatically generates the agent key and certificate within the agent container. The activation code is valid for one hour.
   
   The following flags and environment variables modify the behavior of the activation and run commands:
   
   | Option | Description |
   | --- | --- |
   | `--name [CONTAINER_NAME]` | Names the container. We recommend adding this so you can identify and manage the container more easily. |
   | `-e WORKATO_AGENT_ACTIVATION_CODE=[ACTIVATION_CODE]` | The activation code for a new agent. Required to activate the agent for the first time. |
   | `-e WORKATO_AGENT_ACTIVATE_ONLY=y` | Generates the agent key and certificate without starting the agent. Refer to [Run an agent using Docker](/en/on-prem/agents/run#run-an-agent-using-docker) to start the agent afterward. Use this to export the certificate and key to a directory on your host machine instead of keeping them inside the container. |
   | `-v /[YOUR_DIRECTORY]/conf:/var/lib/workato-agent/conf` | Mounts a directory on your host machine for the agent's certificate and key. Use this to export the certificate and key to the host, or if you already have a valid certificate and key saved there from a previous activation. |
   | `-v /[YOUR_DIRECTORY]/lib_ext:/usr/lib/workato-agent/lib_ext` | Mounts a directory on your host machine for the agent's custom libraries, such as JDBC drivers. Mounting a host directory here replaces the image's bundled MySQL JDBC driver and the SAP connector implementation file. Extract these files to your mounted directory if you need them. |
   | `--restart [POLICY]` | Optional. Configures whether Docker restarts the container automatically after it stops, crashes, or the host reboots. Refer to the Docker [Restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/) documentation for the available policies. We recommend `unless-stopped` for production use. |
   | `--stop-timeout [SECONDS]` | Optional. Sets how long Docker waits for the agent to shut down gracefully before forcing it to stop with `SIGKILL`. We recommend setting this to `30` to match the agent's own shutdown timeout. Without it, `docker stop` defaults to a 10-second waiting period, which interrupts the agent's graceful shutdown. |
   
     
   
   > **ALLOW TRAFFIC TO WORKATO FROM YOUR SERVER**
   > 
   > Ensure traffic to Workato is allowed from your server to use OPA. Refer to [security allowlists](/en/security/ip-allowlists#traffic-to-workato) to add Workato to your allowlist.
   
   ![Activate](/assets/docker-activate.DtkgqplN.png)_Activate agent and run Docker image_
   
   > **CERTIFICATE VALIDITY PERIOD**
   > 
   > The agent certificate remains valid for 1 year after the generation date.
   > 
   > Renew the certificate before its expiration date to avoid interruptions. Refer to the [Renew agent keys](/en/on-prem/agents/key#renew-agent-keys) guide for more information.
   
9. Return to Workato and click **Next**.
   
10. Click **Test agent** to confirm that your on-prem agent works as expected.
    
    ![Test](/assets/test-agent-setup.BqTxbvVM.png)_Test agent_
    
11. Click **Done** to complete the setup.
    

> **PRIVATE KEY**
> 
> Workato doesn't have access to your private key file (`cert.key`) in the OPA `conf` folder. Ensure you protect this file from unauthorized access.

---

# CRNRSTN Quick Start Guide ::

The CRNRSTN Suite :: can be configured for your environment(s) within a short amount of time. Only FTP access to web accessible directory for each environment is needed. This guide will convey learnings that I have gained from working with CRNRSTN over the last 4 years and will help to reduce the amount of friction experienced during the configuration/installation process. In general, if all hosting environments have been defined and configured correctly within the CRNRSTN config file, you will be good to go. Forgetting to replace DEMO config data and placeholders with real data, incorrect paths to resources, and inserting typos are the three (3) main sources of CRNRSTN configuration errors.

Overview of configuration/installation steps ::
1) Download the CRNRSTN repository from GitHub.
2) Promote all CRNRSTN files to all hosting environments where your application will be running.
3) Update the CRNRSTN configuration file, _crnrstn.config.inc.php, to have it represent the full landscape your application's hosting environment(s) using the $_SERVER data presented by crnrstn_config_debug.php within each environment. The CRNRSTN debugger assumes that $_SERVER param "SERVER_NAME" has been defined for each environment...so at least define that one (1) SERVER param through defineEnvResource().
4) Promote this updated CRNRSTN configuration file to all your environments.
5) Run the debug file (crnrstn_config_debug.php) within each environment to ensure that SERVER_NAME is returned. Display of the correct SERVER_NAME will indicate that environmental detection is working for that environment. Use the "clear session data" link on the debug page to refresh $_SESSION with any updated CRNRSTN configuration data.
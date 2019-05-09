This is a guide for how to join a test server for the Nexus Forever project. If you would like to set up your own server, you can follow the guide [[here|Server-Setup-Guide]], but keep in mind that this is a complex process best suited to contributing developers.

> NOTE: Nexus Forever is built off the same client that existed at the time of WildStar's shutdown. If you still have that client (updated with the last Live patch), then you are ready to proceed with this guide. 

## Making a Copy of the Client

Before making any changes to your client, it's good to make a fresh copy. That way, if something goes wrong, you'll still have an unaltered version of the client.

To make a copy:

1. Navigate to wherever your client is installed on your computer. 
2. Right-click the WildStar folder.
3. Select **Copy**.
4. Right-click somewhere else in the containing folder.
5. Select **Paste**.
6. Wait for the copy to finish (this could take several minutes).
7. Rename the new copy to differentiate it from the original. Example: WildStar (Server Name).

## Redirecting Your Client to A Test Server

> NOTE: To obtain the necessary files for this step, you will have to ask for them in the Nexus Forever Discord server. Once you have them, follow the steps below.

1. Copy config.json, Newtonsoft.Json.dll, and NexusForever.ClientConnector.exe into your WildStar/Client64 folder.
2. Right-click the NexusForever.ClientConnector.exe and choose 'Run as administrator.'

This should start the game and get you as far as the WildStar login screen. If you run into a problem, you can ask for help in the #help channel on the Nexus Forever Discord channel. 

## Making An Account

The process for making an account varies from server to server. Some have default accounts you can log into, while others have a process for setting up your own. Consult the readme file for the test server you're trying to connect to for details on this.

## Orienting Yourself In-Game

Once you're in-game, you can begin to explore all the content that's been implemented so far (click [[here|Project-Status]] for a list). Be sure to check out the [[list of in-game commands|List-of-In-Game-Commands]] to help you get started. 

If you come across a bug while exploring, you can submit a bug using our [[bug submission guide|Bug-Submission-Guide]]. 
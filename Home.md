# Junction Box

What is it? 
     A tool to configure the integrations between the instance like SURF, HI, APPSTORE, PARTNER-PORTAL etc at the sub-production level. 
It should include the post clone hook on the production instance which should refer to the configuration set in this tool to apply the integration settings after cloning from the production instance.

Who will benefit from it?
    Because each layer is owned by a different team, co-ordinating across the teams to setup a end-to-end integration setup is time consuming. With this tool, the setup will be made available at one central location and is secured to only few developers to control the configuration changes. Every developer can simply view the integration details to get to know the connected instances across the functionality.

How to implement it?
    A scoped app on SURF?? to configure the integration between instances along with the configuration changes (scriptable code) on each instance to be executed whenever a change is made.
    And the security of this configuration be made available to only a restrictive group.




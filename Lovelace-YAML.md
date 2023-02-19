I started editing/creating my dashboards in YAML when @ArveVM showed me how it's done.  
The possibility to split the UI into files, and to reuse files where you need them appealed to me as a developer.  
It resembles the DRY principle, but there are some limitations that makes it a bit different.

I also uses packages for my configuration, so it's nice to be able to do all the configuration in Visual Studio Code.

To get started, you need to enable YAML-mode for lovelace.  
This is done by adding a section to `configuration.yaml`, like this:

```
lovelace:
  mode: yaml
```

This will, however make ALL your dashboards impossible to edit i the UI.  
Instead you can use the `mode: storage`, that way only the dashboards you specify in yaml are controlled by yaml.  
This is practical if other people want to make their own dashboards without having to use yaml.

The next thing you need to do is specify one or more dashboards.  
This is done by adding something like this in your configuration.yaml

```
  dashboards:
    test-dashboard.yaml: #use hyphens (-) if you want more than one word in the name
      mode: yaml
      title: Test dashboard
      icon: mdi:wizard-hat
      show_in_sidebar: true
      filename: test_dashboard.yaml
```
The complete configuration that you need to put in configuration.yaml, or if you use packages, in a package is
```
lovelace:
  mode: storage
  dashboards:
    test-dashboard: #use hyphens (-) if you want more than one word in the name
      mode: yaml
      title: Test dashboard
      icon: mdi:wizard-hat
      show_in_sidebar: true
      filename: test_dashboard.yaml
```
When you have added this to your configuration.yaml, you need to restart Home Assistant.  
After restarting Home Assistant, you have a dashboard in your sidepanel like this.  
![yamlDashboardSidePanel](https://user-images.githubusercontent.com/1955294/219981428-77064a82-83ae-4e15-92fd-0d246664875b.png)



You can read more about this in [the official documentation here](https://www.home-assistant.io/dashboards/dashboards/)
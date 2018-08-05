## Creating alert.rules file for Alert Management.
- **File Path** (path)/prometheus-2.3.1.linux-amd64/alert.rules
### Sample alerting file.
![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/alert_rules.jpg)
- **alert-**Define alert Name.
- **expr-**Defining alert threshold. Or alert configuration.
- **for-**Time to wait before firing.

#### Check rules
- ./promtool check rules (File Path)/alert.rules

## Downloading Alertmanager
- curl -LO https://github.com/prometheus/alertmanager/releases/download/v0.15.1/alertmanager-0.15.1.linux-amd64.tar.gz
- tar -xvzf alertmanager-0.15.1.linux-amd64.tar.gz

## Configuring alertmanager.yml file.
- nano /alertmanager-0.15.1.linux-amd64/alertmanager.yml

### Configuring alertmanager to send Email alerts.
- Configure Alertmanager to send emails using Gmail. We need to provide the SMTP server's address, using the smtp_smarthost directive, as well as the address we want to send emails from, using the smtp_from directive. Define smtp_auth_username and smtp_auth_password generated from gmail.

- Put the SMTP configuration under the global directive, as it's used to specify parameters valid in all other configuration contexts. This includes SMTP configuration in our case, and can also include API tokens for various integrations:

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/alertmanager_1.jpg)

- At this point, Alertmanager knows how to send emails, but we need to define how it will handle incoming alerts using the route directive. The route directive is applied to every incoming alert and defines properties such as how Alertmanager will group alerts, who is the default recipient, or how long Alertmanager will wait before sending an initial alert.

- To group alerts, use the group_by sub-directive, which takes an inline array of labels (such as ['label-1', 'label-2']). Grouping ensures that alerts containing the same labels will be grouped and sent in the same batch.

Every route directive has a single receiver defined using the receiver sub-directive. If you want to add multiple receivers, you'll need to either define multiple receivers under the same directive or nest multiple route directives using the routes sub-directive. 

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/alertmanager_2.png)

- If you want to match and send notifications only about specific alerts, you can use the match and match_re sub-directives to filter out alerts by their label's value. The match sub-directive represents equality match, where the match_re sub-directive represents matching via regular expressions.

Now  configure the email-me receiver so you can receive notifications for alerts. Under the receivers directive you can define receivers containing the name and appropriate configuration sub-directive. The list of available receivers and instructions on how to configure them is available as the part of Alertmanager's documentation.

In order to configure the email-me email receiver, we'll use the email_configs sub-directive under the receivers directive:

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/alertmanager_3.jpg)
### Complete alertmanager file.

![](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/alertmanager_4.jpg)

### Run alertmanager

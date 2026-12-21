# SSH Failed Login Monitoring
A Debian log-monitoring setup for reviewing failed SSH password attempts with the ELK Stack: Elasticsearch, Logstash, and Kibana.

## Objective
Collect failed SSH login events, extract useful fields, and explore the results in Kibana.

## Tools
- Debian
- Elasticsearch 8.16.1
- Logstash 8.16.1
- Kibana 8.16.1

## How it works
1. SSH authentication events are written to the system authentication log.
2. Logstash reads the log and selects failed-password events.
3. Logstash parses fields such as username, source IP address, and source port.
4. Elasticsearch indexes the selected events.
5. Kibana Discover and the dashboard are used to review the data.

## Kibana data view
The data view lets me search and inspect indexed failed-login events, including their timestamps and parsed fields.
![Kibana data view](<img width="957" height="449" alt="Screenshot 2026-12-21 091912" src="https://github.com/user-attachments/assets/d95cbd2a-ec32-40b7-a7d6-7f6f41a67575" />
)

## Dashboard
The dashboard presents failed-login activity over time and groups events by username and source IP address. It also includes a table of individual event details.
![Failed-login dashboard](<img width="959" height="449" alt="Screenshot 2026-12-21 091516" src="https://github.com/user-attachments/assets/a8302c75-a40c-40db-97c6-dc350617b1b2" />
)

## Repository contents
- `config/02-failed-login.conf` — sanitized Logstash pipeline configuration.
- `screenshots/` — Kibana data view and dashboard screenshots.

## Notes

This setup was created for learning and lab use. The repository does not include authentication logs, Elasticsearch data, passwords, or tokens.

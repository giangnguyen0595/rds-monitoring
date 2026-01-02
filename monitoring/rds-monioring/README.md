# RDS Monitoring Stack with Prometheus and Grafana
## 🚀 Setup Instructions
### Docker setup for Prometheus and Grafana
This setup will:
- Deploy Prometheus and Grafana
- Configure Prometheus to scrape RDS metrics
- Add Prometheus as a data source in Grafana 
- Create a Grafana dashboard to visualize metrics 
- Provision alerts for abnormal connection patterns (e.g., connections > 100)

#### Prerequisites
- Docker and Docker Compose installed
- AWS credentials with cloudwatch:GetMetricData permissions
- RDS Enhanced Monitoring and Performance Insights enabled (see part A)

#### 1. Configure Environment
Edit .env with your credentials and Grafana admin login:
```hcl
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=admin
AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID>
AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY>
```
#### 2. Configure CloudWatch Exporter

- Edit config.yml to include the RDS metrics you want (e.g. DatabaseConnections, CPUUtilization, FreeableMemory, etc.)

- Make sure to replace database-1 with your actual RDS instance identifier.

#### 3. Launch the stack
```bash
docker-compose up -d --build
```
### 4. Access Grafana

Navigate to: http://localhost:3000

Login with the credentials from .env


### 5. Verify Dashboard

Confirm RDS metrics appear on the preloaded "RDS Monitoring" dashboard

### 6. Test Alerts

- Review provisioned alert rules under Alerting > Alert Rules
- Confirm that the rule for High RDS Connection Count is listed and functional
- You can simulate alerting by lowering the threshold or manipulating data


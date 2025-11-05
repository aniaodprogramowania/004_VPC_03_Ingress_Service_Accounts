# Google Cloud VPC Firewall Rules - Target as Service Account

## Step-01: Introduction
In this guide, we will learn:
- Create a **Firewall Ingress Rule** with Target as **Service Account**
- Understand how service accounts provide identity-based firewall control
- Compare service account targeting with tags and all-instances approaches

**Why are we doing this?**  
Using service accounts for firewall targeting provides:
- **Identity-based security**: Firewall rules tied to service account identity, not just network tags
- **IAM integration**: Combines network security with identity and access management
- **Better security model**: Service accounts can't be easily changed like tags
- **Compliance**: Easier to audit and track which identities have network access
- **Automation-friendly**: Works well with infrastructure-as-code and deployment automation

This is the most secure approach for production environments, especially when combined with least-privilege IAM policies.

---

## Step-02: Create VM Instance

**What we do:**
```bash
# Set Project 
gcloud config set project ania-levelup

# Create VM in mysubnet1 with startup-script nginx-vpc.sh
cd 04-VPC-Firewall-Rules-Ingress-SA
gcloud compute instances create myvm3-service-accounts \
    --zone=us-central1-a \
    --machine-type=e2-micro \
    --network-interface=subnet=mysubnet1 \
    --metadata-from-file=startup-script=nginx-vpc.sh

# Important Note: Upload nginx-vpc.sh to Google Cloud shell if running gcloud commands on cloud shell

# List Compute Instances (Optional)
gcloud compute instances list   

# Describe Compute Instance to view Network and Service Account configuration
gcloud compute instances describe myvm3-service-accounts --zone=us-central1-a

# Get the service account associated with the VM
gcloud compute instances describe myvm3-service-accounts \
    --zone=us-central1-a \
    --format='get(serviceAccounts[0].email)'
```

**Verify Application Deployment:**
1. Verify if Compute Instance deployed in vpc2-custom network, in mysubnet1
2. Verify VM Instance Internal IP Address
3. Verify VM Instance External IP Address
4. Verify the service account attached to the VM (by default: Compute Engine default service account)
5. Perform curl and telnet tests:
```bash
telnet EXTERNAL_IP 80
curl EXTERNAL_IP
```
6. Access Application via browser:
```
http://<EXTERNAL-IP>
```

**Expected Observation:**
- Connection should **FAIL** because there is no firewall rule allowing port 80
- Note the service account email - it should be the Compute Engine default service account (format: PROJECT_NUMBER-compute@developer.gserviceaccount.com)

**Why are we doing this?**  
By default, GCE VMs run with the Compute Engine default service account. Understanding which service account is attached to your VM is crucial because:
- Firewall rules can target specific service accounts
- IAM permissions are tied to service accounts
- Service accounts provide the VM's identity within GCP
- Multiple VMs can share the same service account, making firewall management easier

---

## Step-03: Create Ingress Firewall Rule with Service Account Target

**What we do:**

**First, get your project number and construct the default service account email:**
```bash
# Get project number
PROJECT_NUMBER=$(gcloud projects describe ania-levelupm --format='get(projectNumber)')
echo "Project Number: $PROJECT_NUMBER"

# Construct default compute service account
SERVICE_ACCOUNT="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"
echo "Service Account: $SERVICE_ACCOUNT"

# Alternative: Get service account directly from the VM
SERVICE_ACCOUNT=$(gcloud compute instances describe myvm3-service-accounts \
    --zone=us-central1-a \
    --format='get(serviceAccounts[0].email)')
echo "Service Account from VM: $SERVICE_ACCOUNT"
```

**Option 1: Using Web Console**
- Go to VPC Networks → vpc2-custom → FIREWALLS → ADD FIREWALL RULE
- **Name:** fw-ingress-80-service-accounts
- **Description:** Allow inbound port 80 for all instances with specified service account
- **Network:** vpc2-custom
- **Priority:** 1000
- **Direction of traffic:** Ingress
- **Action on match:** Allow
- **Targets:** Specified Service Account
- **Service account scope:** In this project
- **Target service account:** Select Compute Engine default service account from dropdown
- **Source filter:** IPv4 ranges
- **Source IPv4 range:** 0.0.0.0/0
- **Second source filter:** None
- **Destination filter:** None
- **Protocols and ports:** Specified protocols and ports
- **TCP:** 80
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create ingress firewall rule targeting service account
gcloud compute firewall-rules create fw-ingress-80-service-accounts \
    --project=ania-levelupm \
    --description="Allow inbound port 80 for all instances with specified service account" \
    --direction=INGRESS \
    --priority=1000 \
    --network=vpc2-custom \
    --action=ALLOW \
    --rules=tcp:80 \
    --source-ranges=0.0.0.0/0 \
    --target-service-accounts=$SERVICE_ACCOUNT

# Verify firewall rule creation
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute firewall-rules describe fw-ingress-80-service-accounts
```

**Why are we doing this?**  
Service account-based firewall rules provide the strongest security model:
- **Identity verification**: Rules apply based on the VM's service account, not just network location or tags
- **Immutable identity**: Service accounts are harder to change than tags (requires stopping the VM)
- **IAM integration**: Combines network security with IAM permissions
- **Audit trail**: Service account usage is logged and can be audited
- **Principle of least privilege**: Each workload can have its own service account with minimal permissions

**Key differences from other targeting methods:**
- **vs All Instances**: Much more granular - only affects VMs with specific service account
- **vs Target Tags**: More secure - tags can be added/removed easily, service accounts require VM restart
- **Best for**: Production workloads where you need strong identity-based security

---

## Step-04: Access Application Deployed in VM

**What we do:**
```bash
# List Compute Instances
gcloud compute instances list   

# Get External IP of the instance
EXTERNAL_IP=$(gcloud compute instances describe myvm3-service-accounts \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

echo "External IP: $EXTERNAL_IP"

# Verify the service account (to confirm firewall rule matches)
gcloud compute instances describe myvm3-service-accounts \
    --zone=us-central1-a \
    --format='get(serviceAccounts[0].email)'
```

**Verify Application Access:**
1. Perform curl and telnet tests:
```bash
telnet $EXTERNAL_IP 80
curl $EXTERNAL_IP
```
2. Access Application via browser:
```
http://<EXTERNAL-IP>
```

**Expected Observation:**
- Connection should **SUCCEED** - application should be accessible
- The firewall rule applies because the VM uses the Compute Engine default service account that matches the rule's target
- You should see the nginx welcome page or your custom web content

**Why are we doing this?**  
This verification confirms:
- The firewall rule correctly targets VMs by service account
- Network traffic is allowed based on the VM's identity (service account)
- The integration between IAM and network security is working

**Important concept**: If you create another VM with a different service account, this firewall rule will NOT apply to it, even if it's in the same network. This demonstrates the granular, identity-based security model.

---

## Step-05: Clean Up Resources

**What we do:**
```bash
# Delete firewall rule
gcloud compute firewall-rules delete fw-ingress-80-service-accounts --quiet

# List and Delete Compute Instance
gcloud compute instances list 
gcloud compute instances delete myvm3-service-accounts \
    --zone=us-central1-a \
    --delete-disks=all \
    --quiet

# Verify cleanup
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute instances list
```

**Why are we doing this?**  
Proper resource cleanup:
- Prevents unnecessary compute and storage charges
- Maintains a clean project environment
- Removes unused firewall rules that could create security confusion
- Demonstrates good cloud hygiene practices

---

## Summary

In this tutorial, you learned:
- **Service Account Targeting**: How to use service accounts for identity-based firewall rules
- **IAM Integration**: How network security combines with identity management
- **Default Service Account**: Understanding the Compute Engine default service account
- **Security Model**: Why service accounts provide stronger security than tags or all-instances

**Comparison: All Three Targeting Methods**

| Aspect | All Instances | Target Tags | Service Account |
|--------|---------------|-------------|-----------------|
| **Scope** | Every VM in network | VMs with matching tags | VMs with matching service account |
| **Security Level** | Low (very broad) | Medium (tag-based) | High (identity-based) |
| **Ease of Change** | N/A (always applies) | Easy (add/remove tags anytime) | Hard (requires VM stop) |
| **IAM Integration** | None | None | Full integration |
| **Auditability** | Low | Medium | High (full audit trail) |
| **Use Case** | Dev/test only | General production | Sensitive production workloads |
| **Management Complexity** | Simplest | Moderate | Most complex |
| **Best For** | Quick testing | Most production scenarios | High-security environments |

**When to Use Service Account Targeting:**
1. ✅ Production workloads with sensitive data
2. ✅ Compliance requirements (SOC 2, HIPAA, PCI-DSS)
3. ✅ Multi-tier applications where each tier needs different security
4. ✅ When you need full audit trails of network access
5. ✅ Automated deployments with infrastructure-as-code
6. ✅ When combining network security with IAM policies

**When NOT to Use Service Account Targeting:**
1. ❌ Quick development and testing (use "all instances")
2. ❌ Frequently changing VM configurations (use tags)
3. ❌ Simple environments with minimal security requirements

**Best Practices for Service Account-Based Firewalls:**

1. **Create custom service accounts** for different workload types:
```bash
# Example: Create service accounts for different tiers
gcloud iam service-accounts create web-tier-sa \
    --display-name="Web Tier Service Account"

gcloud iam service-accounts create app-tier-sa \
    --display-name="Application Tier Service Account"

gcloud iam service-accounts create db-tier-sa \
    --display-name="Database Tier Service Account"
```

2. **Use least-privilege principle**:
   - Each service account should have only the permissions it needs
   - Different tiers = different service accounts = different firewall rules

3. **Document your service account strategy**:
   - Maintain a clear mapping of which service accounts are used for which purposes
   - Include this in your infrastructure documentation

4. **Combine with IAM policies**:
   - Firewall rules control network access
   - IAM policies control API and resource access
   - Together they provide defense-in-depth

5. **Regular audits**:
   - Review which VMs use which service accounts
   - Check firewall rules for unused service accounts
   - Use Cloud Asset Inventory for compliance reporting

**Example Production Setup:**

```bash
# Web tier: Allow HTTP/HTTPS from internet
gcloud compute firewall-rules create web-tier-ingress \
    --network=vpc2-custom \
    --direction=INGRESS \
    --action=ALLOW \
    --rules=tcp:80,tcp:443 \
    --source-ranges=0.0.0.0/0 \
    --target-service-accounts=web-tier-sa@PROJECT_ID.iam.gserviceaccount.com

# App tier: Allow only from web tier service account
gcloud compute firewall-rules create app-tier-ingress \
    --network=vpc2-custom \
    --direction=INGRESS \
    --action=ALLOW \
    --rules=tcp:8080 \
    --source-service-accounts=web-tier-sa@PROJECT_ID.iam.gserviceaccount.com \
    --target-service-accounts=app-tier-sa@PROJECT_ID.iam.gserviceaccount.com

# DB tier: Allow only from app tier service account
gcloud compute firewall-rules create db-tier-ingress \
    --network=vpc2-custom \
    --direction=INGRESS \
    --action=ALLOW \
    --rules=tcp:3306 \
    --source-service-accounts=app-tier-sa@PROJECT_ID.iam.gserviceaccount.com \
    --target-service-accounts=db-tier-sa@PROJECT_ID.iam.gserviceaccount.com
```

This creates a secure, multi-tier architecture where:
- Web servers can only talk to app servers
- App servers can only talk to database servers
- Each tier is identified by its service account
- Network segmentation is enforced at the identity level

**Key Takeaway:** Service account-based firewall rules provide the strongest security model by combining network controls with identity management, making them ideal for production environments with compliance requirements.

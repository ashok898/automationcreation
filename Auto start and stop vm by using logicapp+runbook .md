Azure VM auto-start and JIT access with Logic App and Automation
This guide documents a complete, reusable setup to start Azure VMs on-demand and grant Just-in-Time (JIT) access for RDP/SSH via a Logic App trigger and Azure Automation Runbook. It includes prerequisites, setup, RBAC, Defender for Cloud JIT configuration, the full runbook script, and ways to trigger without Azure Portal access.



Prerequisites and planning
	• Subscription and resource info: Subscription ID, target Resource Groups, Automation Account.
	• Modules in Automation Account: Az.Accounts, Az.Compute, Az.Security imported (updated to latest).
	• Managed identities: System-assigned identities enabled for both the Automation Account and the Logic App.
	• RBAC roles ready: Contributor and Reader as outlined below.
	• VM tags: Decide which VMs should auto-start (use tag AutoStart=True).

RBAC and identities
Logic app identity
	• Enable identity: Logic App → Settings → Identity → Turn on System assigned → Save.
	• Assign roles: 
		○ Subscription scope: Reader (allows metadata reads and job initiation context).
		○ Automation Account scope: Contributor (create jobs).
		○ VM resource group scope: Reader (optional, if your flow needs to enumerate VMs here).
Automation account identity
	• Confirm identity: Automation Account → Identity → System assigned enabled.
	• Assign roles: 
		○ VM resource group scope: Contributor (start VMs, request JIT).
		○ Optional: Subscription scope: Reader (broader read if needed across RGs).

Defender for Cloud JIT setup
	• Enable JIT: Defender for Cloud → Workload protections → Just-in-time VM access.
	• Register VMs: Add target VMs to JIT (RDP 3389 and SSH 22). 
		○ Baseline behavior: JIT enforces a Deny NSG rule; approvals inject a temporary higher-priority Allow rule for the approved window.
	• If VMs are not registered via portal, the runbook’s Start-AzJitNetworkAccessPolicy still works if Defender for Cloud JIT is available on the subscription and VM supports it.

Runbook creation and script
Create the runbook
	• Path: Automation Account → Runbooks → Create a runbook.
	• Name: AutoStart-VMs.
	• Type: PowerShell.
	• Publish: After adding the script below, publish (not draft).
Runbook script (final)
<#
.SYNOPSIS
    Start all Azure VMs tagged AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    Connects with Automation Account Managed Identity, starts tagged VMs,
    and approves JIT access (ports 3389, 22) for a defined duration.
.NOTES
    Requires modules: Az.Accounts, Az.Compute, Az.Security

<#
.SYNOPSIS
    Start all Azure VMs with tag AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    This runbook connects to Azure using the Automation Account’s Managed Identity,
    starts tagged VMs, and requests Just-in-Time access for ports 3389 (RDP) and 22 (SSH) for 2 hours.
.NOTES
    Requires: Az.Accounts, Az.Compute, Az.Security modules
#>
# -------------------------------
# CONFIGURATION SECTION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"
$TagName  = "AutoStart"
$TagValue = "True"
$JITDurationHours = 2
$PortsToRequest = @(3389, 22)  # RDP and SSH
# -------------------------------
# CONNECT TO AZURE
# -------------------------------
Write-Output "Connecting to Azure..."
Connect-AzAccount -Identity
Set-AzContext -SubscriptionId $SubscriptionId
# -------------------------------
# GET VMs BY TAG
# -------------------------------
Write-Output "Searching for VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue"
    exit
}
# -------------------------------
# START VMs + APPROVE JIT ACCESS
# -------------------------------
foreach ($vm in $vmList) {
    $vmName = $vm.Name
    $rgName = $vm.ResourceGroupName
    $location = $vm.Location
    Write-Output "Starting VM: $vmName in Resource Group: $rgName"
    try {
        Start-AzVM -Name $vmName -ResourceGroupName $rgName -ErrorAction Stop
        Write-Output "Successfully started $vmName"
    }
    catch {
        Write-Error "Failed to start $vmName in $rgName. Error: $_"
        continue
    }
    # Build JIT port access request
    $portRequests = @()
    foreach ($port in $PortsToRequest) {
        $portRequests += @{
            PortNumber = $port
            Protocol = "*"
            AllowedSourceAddressPrefix = "*"  # Replace with your IP for tighter security
            MaxRequestAccessDuration = "PT${JITDurationHours}H"
        }
    }
    # Approve JIT access (creates Allow NSG rule above Deny)
    Write-Output "Approving JIT access for $vmName on ports: $($PortsToRequest -join ', ')"
    try {
        Start-AzJitNetworkAccessPolicy -ResourceGroupName $rgName `
            -Location $location `
            -VirtualMachineName $vmName `
            -Port $portRequests `
            -ErrorAction Stop
        Write-Output "JIT access approved for $vmName on ports: $($PortsToRequest -join ', ')"
    }
    catch {
        Write-Error "Failed to approve JIT access for $vmName. Error: $_"
    }
}
Write-Output "Runbook execution completed."


Logic app workflow
Create logic app
	• Path: Create a Logic App (Consumption) named StartVM-OnDemand.
Designer steps
	• Step 1 – Trigger: When an HTTP request is received.
		○ Method: POST only (no schema required).
		○ Copy the generated URL for use in PowerShell/Postman.
	• Step 2 – Action: Azure Automation → Create job.
		○ Connection: Use Logic App’s Managed Identity.
		○ Subscription: 6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a.
		○ Resource group: AVD-W365-AE.
		○ Automation account: autostart-vms.
		○ Runbook name: AutoStart-VMs.
		○ Wait for job: False.
		○ Parameters: Leave empty (script is parameterless).
	• Step 3 – Optional response: Response.
		○ Status code: 200.
		○ Body: 
{
  "status": "success",
  "message": "VMs started and JIT access granted.",
  "timestamp": "@{utcNow()}"
}
Logic app RBAC validation
	• Check: Logic App identity assigned roles above and connection created with Managed Identity.
	• Run history: Ensure Create job shows Succeeded and returns jobId.

Tagging VMs for auto-start
	• VMs → Tags: Add tag to all intended VMs. 
		○ Key: AutoStart
		○ Value: True
	• Verify: Get-AzVM -Status lists these VMs and script finds them.

Triggering and testing
Trigger with PowerShell
# Replace with your Logic App POST URL (from trigger)
$logicAppUrl = "<your-logicapp-url>"
Invoke-RestMethod -Method Post -Uri $logicAppUrl
Trigger with curl
curl -X POST "<your-logicapp-url>"
Validate outcomes
	• Automation jobs: Automation Account → Jobs → Job created by Logic App.
	• VM status: VM transitions Stopped → Running.
	• JIT approvals: Defender for Cloud → JIT → VM shows Approved for ports 3389/22.
	• NSG rules: Temporary Allow inbound rule above Deny during the window.
	• Connectivity: RDP/SSH using VM’s public IP works within JIT window.

Troubleshooting checklist
	• BadRequest on Create job:
		○ Runbook name mismatch: Must exactly match AutoStart-VMs.
		○ Connection auth: Ensure Managed Identity connection and valid roles.
		○ Runbook state: Must be Published.
	• VM not starting:
		○ Automation identity permissions: Contributor on VM’s resource group.
		○ Tag missing: AutoStart=True not present.
		○ Module versions: Az modules imported and up to date.
	• RDP blocked:
		○ JIT window active: Confirm Approved status and duration not expired.
		○ Source IP match: If $AllowedSource is not "*", ensure your public IP matches.
		○ Windows firewall: RDP allowed on the VM OS.
	• GET vs POST error on Logic App:
		○ Use POST method; browsers send GET (will be rejected).

Optional enhancements
	• Restrict JIT source: Set $AllowedSource to your public IP or pass from Logic App trigger as a parameter.
	• Audit logging: Add runbook logs to Log Analytics Workspace for job output and approvals.
	• Dashboard button: Create Azure Portal dashboard tile that triggers the Logic App (custom link).
	• Scheduled runs: Add a recurrence trigger for predefined startup windows.

Quick RCS summary
	• Root cause addressed: Manual portal dependency for VM startup and secure access.
	• Change implemented: Logic App → Automation Runbook flow to auto-start tagged VMs and approve JIT access.
	• Solution: Parameterless, identity-based runbook using Start-AzVM and Start-AzJitNetworkAccessPolicy; Logic App HTTP POST endpoint to trigger on demand.
	• Outcome: Self-service, audited, time-bound access with reduced exposure and no portal reliance.
If you want this packaged as a Markdown file for your repo or need a variant with IP restriction and parameterized inputs, I can tailor it immediately.


To trigger logic app

 Invoke-RestMethod -Method Post -Uri "https://prod-30.austriaeast.logic.azure.com:443/workflows/5919587ab3684427a4545a70cda16662/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=Bb-zJdFLVp7oZu2C1n06M2IfVJz0NNDf-NOOPPx7-lw"
<#
.SYNOPSIS
    Start all Azure VMs with tag AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    This runbook connects to Azure using the Automation Account’s Managed Identity,
    starts tagged VMs, and requests Just-in-Time access for ports 3389 (RDP) and 22 (SSH) for 2 hours.
.NOTES
    Requires: Az.Accounts, Az.Compute, Az.Security modules
#>
# -------------------------------
# CONFIGURATION SECTION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"
$TagName  = "AutoStart"
$TagValue = "True"
$JITDurationHours = 2
$PortsToRequest = @(3389, 22)  # RDP and SSH
# -------------------------------
# CONNECT TO AZURE
# -------------------------------
Write-Output "Connecting to Azure..."
Connect-AzAccount -Identity
Set-AzContext -SubscriptionId $SubscriptionId
# -------------------------------
# GET VMs BY TAG
# -------------------------------
Write-Output "Searching for VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue"
    exit
}
# -------------------------------
# START VMs + APPROVE JIT ACCESS
# -------------------------------
foreach ($vm in $vmList) {
    $vmName = $vm.Name
    $rgName = $vm.ResourceGroupName
    $location = $vm.Location
    Write-Output "Starting VM: $vmName in Resource Group: $rgName"
    try {
        Start-AzVM -Name $vmName -ResourceGroupName $rgName -ErrorAction Stop
        Write-Output "Successfully started $vmName"
    }
    catch {
        Write-Error "Failed to start $vmName in $rgName. Error: $_"
        continue
    }
    # Build JIT port access request
    $portRequests = @()
    foreach ($port in $PortsToRequest) {
        $portRequests += @{
            PortNumber = $port
            Protocol = "*"
            AllowedSourceAddressPrefix = "*"  # Replace with your IP for tighter security
            MaxRequestAccessDuration = "PT${JITDurationHours}H"
        }
    }
    # Approve JIT access (creates Allow NSG rule above Deny)
    Write-Output "Approving JIT access for $vmName on ports: $($PortsToRequest -join ', ')"
    try {
            -Location $location `
            -VirtualMachineName $vmName `
            -Port $portRequests `
            -ErrorAction Stop
        Write-Output "JIT access approved for $vmName on ports: $($PortsToRequest -join ', ')"
    }
    catch {
        Write-Error "Failed to approve JIT access for $vmName. Error: $_"
    }
}
Write-Output "Runbook execution completed."



<img width="1848" height="846" alt="image" src="https://github.com/user-attachments/assets/46ddf426-8447-4c15-8dfb-c8a9cf6cbbc3" />

<img width="1690" height="681" alt="image" src="https://github.com/user-attachments/assets/3c20d87d-fb03-4708-9556-7c3f70f26b4e" />
<img width="1870" height="842" alt="image" src="https://github.com/user-attachments/assets/137db74b-88f3-48cc-9a22-01f4c053b18e" />

<img width="1368" height="738" alt="image" src="https://github.com/user-attachments/assets/2100a45d-1946-4318-9b61-0cae5b722eee" />

<img width="1368" height="738" alt="image" src="https://github.com/user-attachments/assets/ea742059-b2bf-4b08-9ba5-8870442e7a02" />
<img width="1643" height="690" alt="image" src="https://github.com/user-attachments/assets/98e2ede2-0657-41c3-8ec9-b36ab2697c42" />
<img width="1242" height="628" alt="image" src="https://github.com/user-attachments/assets/6a63e2b1-f593-421e-b8ff-f47210db3527" />

<img width="1493" height="692" alt="image" src="https://github.com/user-attachments/assets/edd1ffbf-d69a-4dc5-b017-beac7fb23a32" />
<img width="1899" height="847" alt="image" src="https://github.com/user-attachments/assets/03472a9d-81da-41eb-b983-6b9351735b61" />
<img width="1570" height="672" alt="image" src="https://github.com/user-attachments/assets/f16bbb21-a1f3-4451-886d-608b04e0e685" />

<img width="1726" height="731" alt="image" src="https://github.com/user-attachments/assets/dbdb36ba-d649-4adb-a956-fa7b4f6a9480" />


<img width="1665" height="799" alt="image" src="https://github.com/user-attachments/assets/4944e4eb-27ce-4a3e-b5c0-72efb32e2cd1" />

<img width="1463" height="852" alt="image" src="https://github.com/user-attachments/assets/1e2c1cf3-20a5-4437-a3a8-fd322c7e3faa" />

<img width="1906" height="678" alt="image" src="https://github.com/user-attachments/assets/acb82feb-9ad6-4730-89a4-7f4a4dbde168" />
<img width="1663" height="351" alt="image" src="https://github.com/user-attachments/assets/f0f552ce-a6d2-4758-afdb-59e997f830a1" />








Invoke-RestMethod -Method Post -Uri "https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"

<img width="767" height="113" alt="image" src="https://github.com/user-attachments/assets/652db625-86a7-42af-9d11-6bb7e1ef8a5e" />


Auto Stop vm




<#
.SYNOPSIS
    Stop all Azure VMs tagged AutoStart=True.
.DESCRIPTION
    Connects to Azure using the Automation Account’s Managed Identity,
    finds all VMs with the tag AutoStart=True, and stops them if they are running.
.NOTES
    Requires: Az.Accounts, Az.Compute modules
#>
# -------------------------------
# CONFIGURATION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"  # update if needed
$TagName  = "AutoStop"
$TagValue = "True"
# -------------------------------
# CONNECT
# -------------------------------
Write-Output "Connecting to Azure with Managed Identity..."
Connect-AzAccount -Identity | Out-Null
Set-AzContext -SubscriptionId $SubscriptionId | Out-Null
# -------------------------------
# DISCOVER VMs BY TAG
# -------------------------------
Write-Output "Locating VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue."
    return
}
# -------------------------------
# STOP VMs
# -------------------------------
foreach ($vm in $vmList) {
    $vmName  = $vm.Name
    $rgName  = $vm.ResourceGroupName
    $powerState = $vm.PowerState
    Write-Output "Processing VM: $vmName (State: $powerState)"
    if ($powerState -eq "VM running") {
        Write-Output "Stopping VM: $vmName..."
        try {
            Stop-AzVM -Name $vmName -ResourceGroupName $rgName -Force -ErrorAction Stop
            Write-Output "Stopped: $vmName"
        }
        catch {
            Write-Error "Failed to stop $vmName in $rgName. Error: $_"
        }
    }
    else {
        Write-Output "VM already stopped: $vmName"
    }
}
Write-Output "Runbook completed."






Invoke-RestMethod -Method Post -Uri "https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"




<img width="1773" height="797" alt="image" src="https://github.com/user-attachments/assets/fb725215-81cd-4388-86ff-8d8c3c8e63a9" />


Invoke-RestMethod -Method Post -Uri "https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"

<img width="767" height="113" alt="image" src="https://github.com/user-attachments/assets/eb36047d-22b0-4c58-ad2e-744417a75cae" />

<img width="1773" height="797" alt="image" src="https://github.com/user-attachments/assets/f911f271-06ef-4503-874e-99032ac5e0f6" />


<img width="1814" height="800" alt="image" src="https://github.com/user-attachments/assets/41b23043-7d72-481b-ae1d-491c01946e3e" />

<img width="1464" height="806" alt="image" src="https://github.com/user-attachments/assets/e1d90543-795a-4dab-98e0-fc6496e7d1bb" />
<img width="1686" height="693" alt="image" src="https://github.com/user-attachments/assets/cc613d45-eeb1-4812-83f0-f77ab41119e1" />


<img width="1347" height="599" alt="image" src="https://github.com/user-attachments/assets/e33a0247-d33a-4eb5-966e-c50bdcf54b9d" />

<img width="1903" height="764" alt="image" src="https://github.com/user-attachments/assets/c43a1aec-295a-4208-966c-742a0a2f3452" />


<img width="1473" height="675" alt="image" src="https://github.com/user-attachments/assets/55e5af87-f028-4088-b5d9-2c5e08b5197d" />


Invoke-RestMethod -Method Post -Uri "https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"


Invoke-RestMethod -Method Post -Uri "https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"<img width="1473" height="675" alt="image" src="https://github.com/user-attachments/assets/baa847d4-3c95-4cec-ac1b-5a020bfc2caa" />


"https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA"




<img width="1504" height="721" alt="image" src="https://github.com/user-attachments/assets/155ebbee-0df5-409f-9882-76d7e8d8615a" />

<img width="1478" height="581" alt="image" src="https://github.com/user-attachments/assets/f3e10522-2f10-401c-93c0-eff3d168d66e" />



First link is to stop the vm's , second link is used to start the vm's

![Uploading image.png…]()


        Start-AzJitNetworkAccessPolicy -ResourceGroupName $rgName `
<img width="1142" height="15127" alt="image" src="https://github.com/user-attachments/assets/2eb90133-e986-4ad2-9009-edc69916c584" />

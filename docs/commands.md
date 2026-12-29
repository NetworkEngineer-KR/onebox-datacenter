# PowerShell · PowerCLI · ovftool · NSX API 명령 모음

값 기준 (사전 테스트 환경): 도메인 lms.com / DNS 192.168.2.103 / GW 192.168.2.253
esx-01=101, esx-02=102 (Workstation, 단독) / esx-03=104, esx-04=105 (물리 2.59 위 nested, Nested 클러스터) / vcenter=106 / nsx=206
SSO 도메인 vspehere.local (설치 때 오타 난 그대로)

> 비밀번호는 `<VSPHERE_PASSWORD>`, `<NSX_PASSWORD>` 같은 자리표시자로 바꿔두었어요. URL 안에서는 `!`를 `%21`로 써야 해요.

## 0. PowerCLI 준비 (PC, 처음 한 번)
```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Import-Module VMware.VimAutomation.Core
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false -InvalidCertificateAction Ignore -Confirm:$false
```

## 1. DNS 서버 (DNS VM 안, 관리자 PowerShell)
```
Get-NetAdapter
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.2.103 -PrefixLength 24 -DefaultGateway 192.168.2.253
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 127.0.0.1
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -Name "lms.com" -ZoneFile "lms.com.dns"
Add-DnsServerPrimaryZone -NetworkId "192.168.2.0/24" -ZoneFile "2.168.192.in-addr.arpa.dns"
Add-DnsServerResourceRecordA -ZoneName lms.com -Name dns -IPv4Address 192.168.2.103 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name esx-01 -IPv4Address 192.168.2.101 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name esx-02 -IPv4Address 192.168.2.102 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name esx-03 -IPv4Address 192.168.2.104 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name esx-04 -IPv4Address 192.168.2.105 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name vcenter -IPv4Address 192.168.2.106 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName lms.com -Name nsx -IPv4Address 192.168.2.206 -CreatePtr
```
확인 / 잘못 넣은 레코드 지우기:
```
Get-DnsServerResourceRecord -ZoneName lms.com -RRType A
Get-DnsServerResourceRecord -ZoneName 2.168.192.in-addr.arpa -RRType Ptr
nslookup vcenter.lms.com 127.0.0.1
nslookup 192.168.2.106 127.0.0.1
$z = "2.168.192.in-addr.arpa"
Remove-DnsServerResourceRecord -ZoneName lms.com -RRType A -Name esx-03 -Force
Remove-DnsServerResourceRecord -ZoneName $z -RRType Ptr -Name 103 -RecordData "esx-03.lms.com." -Force
```

## 2. PC에서 DNS 테스트 / hosts
```
"dns","esx-01","esx-02","esx-03","esx-04","vcenter","nsx" | % { Resolve-DnsName "$_.lms.com" -Server 192.168.2.103 -Type A }
Add-Content C:\Windows\System32\drivers\etc\hosts "192.168.2.106 vcenter.lms.com"
```

## 3. 물리 ESXi에 nested ESXi VM 생성
```
Connect-VIServer 192.168.2.59 -User root
Get-VirtualPortGroup -Name "VM Network" | Get-SecurityPolicy | Set-SecurityPolicy -AllowPromiscuous $true -ForgedTransmits $true -MacChanges $true
foreach ($n in "esx-lms-01","esx-lms-02") { New-VM -Name $n -VMHost 192.168.2.59 -Datastore LMS -NumCpu 4 -MemoryGB 8 -DiskGB 40 -DiskStorageFormat Thin -NetworkName "VM Network" -GuestId vmkernel8Guest -CD }
Get-VM esx-lms-01,esx-lms-02 | Get-NetworkAdapter | Set-NetworkAdapter -Type Vmxnet3 -Confirm:$false
$spec = New-Object VMware.Vim.VirtualMachineConfigSpec
$spec.NestedHVEnabled = $true
Get-VM esx-lms-01,esx-lms-02 | % { $_.ExtensionData.ReconfigVM($spec) }
$iso = "[share_iso_image] sdd.sf/VMware-VMvisor-Installer-8.0U3-24022510.x86_64.iso"
Get-VM esx-lms-01,esx-lms-02 | Get-CDDrive | Set-CDDrive -IsoPath $iso -StartConnected $true -Confirm:$false
Start-VM esx-lms-01,esx-lms-02
```

## 4. vCenter CLI 설치 (vcsa-deploy)
```
Mount-DiskImage -ImagePath "$env:USERPROFILE\Desktop\VMware-VCSA-all-8.0.3-24022515.iso" -PassThru | Get-Volume
mkdir C:\vc
notepad C:\vc\vc.json
cd F:\vcsa-cli-installer\win32
.\vcsa-deploy.exe install --accept-eula --acknowledge-ceip --no-ssl-certificate-verification --precheck-only C:\vc\vc.json
.\vcsa-deploy.exe install --accept-eula --acknowledge-ceip --no-ssl-certificate-verification C:\vc\vc.json
```
vc.json 핵심 값: esxi.hostname 192.168.2.59 / datastore LMS / deployment_option tiny / system_name vcenter.lms.com / ip 192.168.2.106 / prefix 24 / gateway 192.168.2.253 / dns_servers 192.168.2.103 / sso.domain_name vsphere.local

## 5. vCenter 인벤토리 구성
```
Connect-VIServer vcenter.lms.com -User administrator@vspehere.local -Password '<VSPHERE_PASSWORD>'
New-Datacenter -Name DC-lms -Location (Get-Folder -NoRecursion)
New-Cluster -Name Nested -Location DC-lms
foreach ($h in "esx-03","esx-04") { Add-VMHost -Name "$h.lms.com" -Location Nested -User root -Password '<VSPHERE_PASSWORD>' -Force }
foreach ($h in "esx-01","esx-02") { Add-VMHost -Name "$h.lms.com" -Location DC-lms -User root -Password '<VSPHERE_PASSWORD>' -Force }
Get-VMHost | Select Name, ConnectionState, Parent
```

## 6. 트러블슈팅
```
ssh-keygen -R 192.168.2.106
ssh root@192.168.2.106
shell
/usr/lib/vmware-vmafd/bin/vmafd-cli get-domain-name --server-name localhost
/usr/lib/vmware-vmdir/bin/vdcadmintool
```
vdcadmintool 3번(비번 초기화) DN: cn=administrator,cn=users,dc=vspehere,dc=local

## 7. NSX Manager 배포 (ovftool)

### 실패 기록
- 1차: `Too many login attempts` → URL에 비밀번호를 넣고 해결 (`!` = `%21`)
- 2차: nested esx-03에 배포 → `This host does not support Intel VT-x`로 전원 켜기 실패
  - 원인: nested VM에 "Expose hardware assisted virtualization" 미설정 + nested 메모리 8GB < NSX small 요구 16GB
- 해결: NSX Manager를 **물리 ESXi에 직접** 배포
- 첫 부팅 약 30분 동안 HTTP 503 / 콘솔 로그인 실패 → 기다리면 웹 로그인 됨

### 물리 ESXi에 직접 배포
DNS에 nsx.lms.com → 192.168.2.206 (A + PTR) 먼저 등록.
```
& "C:\Program Files\VMware\VMware OVF Tool\ovftool.exe" --name=nsx-lms --acceptAllEulas --noSSLVerify --allowExtraConfig --X:injectOvfEnv --powerOn --diskMode=thin --datastore=LMS --network="VM Network" --deploymentOption=small --prop:nsx_role="NSX Manager" --prop:nsx_hostname=nsx --prop:nsx_ip_0=192.168.2.206 --prop:nsx_netmask_0=255.255.255.0 --prop:nsx_gateway_0=192.168.2.253 --prop:nsx_dns1_0=192.168.2.103 --prop:nsx_domain_0=lms.com --prop:nsx_ntp_0=192.168.2.103 --prop:nsx_isSSHEnabled=True --prop:nsx_allowSSHRootLogin=True --prop:nsx_passwd_0="<NSX_PASSWORD>" --prop:nsx_cli_passwd_0="<NSX_PASSWORD>" --prop:nsx_cli_audit_passwd_0="<NSX_PASSWORD>" "$env:USERPROFILE\Desktop\nsx-unified-appliance-4.1.0.0.0.21332677.ova" "vi://root:<PASSWORD_URLENCODED>@192.168.2.59"
```
- 직접 ESXi 대상일 때 `--X:injectOvfEnv`가 없으면 IP 등 prop 값이 안 들어감
- NSX 비밀번호는 12자 이상, 대문자·소문자·숫자·특수문자 포함
- 물리 호스트 여유 메모리 16GB 이상 확인

### nested 호스트에 배포하려면 (VT-x 노출 + 메모리 증설)
```
Connect-VIServer 192.168.2.59 -User root -Password '<VSPHERE_PASSWORD>'
Stop-VMGuest esx-lms-01 -Confirm:$false
$spec = New-Object VMware.Vim.VirtualMachineConfigSpec
$spec.NestedHVEnabled = $true
(Get-VM esx-lms-01).ExtensionData.ReconfigVM($spec)
Set-VM esx-lms-01 -MemoryGB 24 -Confirm:$false
Start-VM esx-lms-01
```

### 상태 확인
```
Test-NetConnection 192.168.2.206 -Port 443
ping -n 2 192.168.2.206 | Out-Null; Get-NetNeighbor -IPAddress 192.168.2.206
Get-VM nsx-lms | Get-NetworkAdapter | Select MacAddress
```

## 8. NSX를 PowerShell로 다루기

### 8-1. SSH (NSX CLI)
```
ssh admin@192.168.2.206
get cluster status
get managers
get interface eth0
get services
get compute-managers
```

### 8-2. REST API 준비 (PowerShell 창 열 때마다 한 번)
```
add-type @"
using System.Net; using System.Security.Cryptography.X509Certificates;
public class TrustAll : ICertificatePolicy { public bool CheckValidationResult(ServicePoint s, X509Certificate c, WebRequest r, int p) { return true; } }
"@
[System.Net.ServicePointManager]::CertificatePolicy = New-Object TrustAll
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$nsx = "https://192.168.2.206"
$h = @{ Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("admin:<NSX_PASSWORD>")) }
```

### 8-3. 조회
```
Invoke-RestMethod "$nsx/api/v1/cluster/status" -Headers $h | Select mgmt_cluster_status, control_cluster_status
(Invoke-RestMethod "$nsx/api/v1/fabric/compute-managers" -Headers $h).results | Select display_name, server
(Invoke-RestMethod "$nsx/api/v1/transport-nodes" -Headers $h).results | Select display_name
```

### 8-4. vCenter를 계산 관리자로 등록
```
$tcp = New-Object Net.Sockets.TcpClient("vcenter.lms.com", 443)
$ssl = New-Object Net.Security.SslStream($tcp.GetStream(), $false, { $true })
$ssl.AuthenticateAsClient("vcenter.lms.com")
$raw = $ssl.RemoteCertificate.GetRawCertData(); $tcp.Close()
$tp = ([Security.Cryptography.SHA256]::Create().ComputeHash($raw) | % { $_.ToString("X2") }) -join ":"
$body = @{
  display_name = "vcenter"; server = "vcenter.lms.com"; origin_type = "vCenter"; set_as_oidc_provider = $true
  credential = @{ credential_type = "UsernamePasswordLoginCredential"; username = "administrator@vspehere.local"; password = "<VSPHERE_PASSWORD>"; thumbprint = $tp }
} | ConvertTo-Json
Invoke-RestMethod "$nsx/api/v1/fabric/compute-managers" -Method Post -Headers $h -ContentType "application/json" -Body $body
```
- 이미 GUI로 등록했으면 POST 하지 말 것 (중복 오류)

## 9. VDS 구성 (vmnic0 = 관리 vSS, vmnic1 + vmnic2 = VDS)

### 9-1. 현재 NIC 상태 확인
```
Get-VMHost | Get-VMHostNetworkAdapter -Physical | Select @{n='Host';e={$_.VMHost.Name}}, Name, BitRatePerSec | Sort Host, Name
Get-VirtualSwitch -Standard | Select @{n='Host';e={$_.VMHost.Name}}, Name, Mtu, @{n='NIC';e={$_.Nic -join ','}}
```
- vSwitch0에 물린 vmnic(보통 vmnic0) = 관리망(vmk0) → 건드리지 말 것

### 9-2. VDS 생성 + 호스트 추가
```
$dc  = Get-Datacenter DC-lms
$vds = Get-VDSwitch VDS-lms -ErrorAction SilentlyContinue
if (-not $vds) { $vds = New-VDSwitch -Name VDS-lms -Location $dc -NumUplinkPorts 2 -Mtu 1600; New-VDPortgroup -VDSwitch $vds -Name DPG-VM -NumPorts 32 | Out-Null }
foreach ($vh in Get-VMHost) { if (-not (Get-VDSwitch -VMHost $vh -Name VDS-lms -ErrorAction SilentlyContinue)) { Add-VDSwitchVMHost -VDSwitch $vds -VMHost $vh } }
```

### 9-3. vSS에서 vmnic1, vmnic2 빼기 (사용 중인지 먼저 확인)
```
Get-VMHost esx-01.lms.com | Get-VirtualPortGroup -Standard | Select VirtualSwitchName, Name
Get-VMHost esx-01.lms.com | Get-VMHostNetworkAdapter -VMKernel | Select Name, PortGroupName, IP
Get-VMHost esx-01.lms.com | Get-VM | Get-NetworkAdapter | Select Parent, NetworkName
Get-VMHost esx-01.lms.com | Get-VMHostNetworkAdapter -Physical -Name vmnic1,vmnic2 | Remove-VirtualSwitchPhysicalNetworkAdapter -Confirm:$false
```

### 9-4. nested 호스트에 NIC 2개 추가 + 재부팅
```
Connect-VIServer 192.168.2.59 -User root -Password '<VSPHERE_PASSWORD>'
foreach ($i in 1..2) { Get-VM esx-lms-01,esx-lms-02 -Server 192.168.2.59 | New-NetworkAdapter -NetworkName "VM Network" -Type Vmxnet3 -StartConnected -Confirm:$false }
Disconnect-VIServer 192.168.2.59 -Confirm:$false
foreach ($hn in "esx-03.lms.com","esx-04.lms.com") { Get-VMHost $hn | Set-VMHost -State Maintenance -Confirm:$false | Out-Null; Get-VMHost $hn | Restart-VMHost -Confirm:$false | Out-Null }
Get-VMHost esx-03.lms.com,esx-04.lms.com | Set-VMHost -State Connected -Confirm:$false
```

### 9-5. vmnic1, vmnic2 → VDS
```
$vds = Get-VDSwitch VDS-lms
foreach ($vh in Get-VMHost) {
  $nics = Get-VMHostNetworkAdapter -VMHost $vh -Physical -Name vmnic1,vmnic2
  Add-VDSwitchPhysicalNetworkAdapter -DistributedSwitch $vds -VMHostPhysicalNic $nics -Confirm:$false
}
Get-VDSwitch VDS-lms | Get-VMHostNetworkAdapter -Physical | Select @{n='Host';e={$_.VMHost.Name}}, Name | Sort Host, Name
```
- 오버레이(GENEVE)는 바깥 경로도 MTU ≥ 1600이어야 함. TEP 간 `vmkping -d -s 1572`로 확인

## 10. iSCSI 연결 (Tenant A)
```
Get-VMHost esx0*.ms.team6.com | Get-VMHostStorage | Set-VMHostStorage -SoftwareIScsiEnabled $true
Get-VMHost esx0*.ms.team6.com | Get-VMHostHba -Type iScsi | Select VMHost, Device, IScsiName
Get-VMHost esx0*.ms.team6.com | Get-VMHostHba -Type iScsi | New-IScsiHbaTarget -Address <iSCSI서버IP> -Type Send
Get-VMHost esx0*.ms.team6.com | Get-VMHostStorage -RescanAllHba
Get-ScsiLun -VMHost esx01.ms.team6.com -LunType disk | Select CanonicalName, CapacityGB, Vendor
New-Datastore -VMHost esx01.ms.team6.com -Name iSCSI-LMS-01 -Path <naa.…> -Vmfs -FileSystemVersion 6
```
Windows iSCSI 대상 서버 쪽:
```
Install-WindowsFeature FS-iSCSITarget-Server -IncludeManagementTools
New-IscsiVirtualDisk -Path "E:\iSCSI\ms-iscsi1.vhdx" -SizeBytes 19GB
New-IscsiServerTarget -TargetName "ms" -InitiatorIds "IQN:*"
Add-IscsiVirtualDiskTargetMapping -TargetName "ms" -Path "E:\iSCSI\ms-iscsi1.vhdx"
Get-IscsiServerTarget | Select TargetName, InitiatorIds, LunMappings | Format-List
```

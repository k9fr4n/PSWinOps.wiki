# Certificate

Discovery of certificates nearing expiration across local or remote certificate stores.

1 function(s) in `Public/certificate/`.

## Functions

- [`Get-ExpiringCertificate`](#get-expiringcertificate) — Find local-store certificates expiring within a threshold of days

## Reference

### Get-ExpiringCertificate

Find local-store certificates expiring within a threshold of days.

Scans one or more local machine certificate stores (My, WebHosting, CA, ...) on one or
more computers and returns the certificates whose NotAfter falls within the given number
of days, sorted by expiry date ascending. Optionally includes already-expired
certificates. Complements Get-SSLCertificate (network endpoints) and
Get-IISCertificateBinding (IIS bindings) on the local-store side.

**Syntax**

```powershell
Get-ExpiringCertificate [-ComputerName <string[]>] [-Credential <System.Management.Automation.PSCredential>] [-DaysUntilExpiration <int>] [-StoreName <string[]>] [-IncludeExpired]
```

**Examples**

```powershell
Get-ExpiringCertificate -DaysUntilExpiration 30
```

Local usage example.

```powershell
Get-ExpiringCertificate -ComputerName 'SRV01' -StoreName 'My','WebHosting' -DaysUntilExpiration 60
```

Remote single-machine example.

```powershell
'SRV01','SRV02' | Get-ExpiringCertificate -IncludeExpired
```

Pipeline usage example.

**Output:** `PSWinOps.ExpiringCertificate`

One object per matching certificate, sorted by NotAfter ascending per machine.

---

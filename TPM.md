# Bypass TPM and SecureBoot when installing Windows 11 on unsupported hardware
During installation press [Shift] + [F10], open registry and create key `LabConfig` under `HKEY_LOCAL_MACHINE\SYSTEM\Setup`:

There add:
```
"BypassTPMCheck"=dword:00000001
"BypassSecureBootCheck"=dword:00000001
```

* [Fuente](https://twitter.com/cadenzza_/status/1408866403743109125)

# Enlaces
* [Update HP TPM Firmware 1.2 to 2.0 using SCCM and HP TPM Configuration Utility](https://www.danielengberg.com/hp-tpm-firmware-version-upgrade-from-1-2-to-2-0-tpm-configuration-utility/)
* [TPM Attestation: What can possibly go wrong?](https://oofhours.com/2019/07/09/tpm-attestation-what-can-possibly-go-wrong/)
* [From Stolen Laptop to Inside the Company Network](https://dolosgroup.io/blog/2021/7/9/from-stolen-laptop-to-inside-the-company-network)
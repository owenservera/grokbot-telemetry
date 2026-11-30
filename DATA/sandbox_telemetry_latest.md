# sandbox_telemetry_parse — 2026-11-30 14:03:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1886552 lines=4176
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4168 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4168} |
| `chromeGpuPssKb` | {'int': 4168} |
| `chromeOtherPssKb` | {'int': 4168} |
| `chromeProcesses` | {'int': 4168} |
| `chromeProfiles` | {'int': 4168} |
| `chromeRendererMaxPssKb` | {'int': 4168} |
| `chromeRendererPssKb` | {'int': 4168} |
| `chromeRenderers` | {'int': 4168} |
| `chromeTabs` | {'int': 4168} |
| `chromeTabsProbedProfiles` | {'int': 4168} |
| `chromeUtilityPssKb` | {'int': 4168} |
| `desktopPssKb` | {'int': 4168} |
| `hostPssKb` | {'int': 4168} |
| `kind` | {'str': 4168} |
| `memAvailableKb` | {'int': 4168} |
| `memTotalKb` | {'int': 4168} |
| `otherPssKb` | {'int': 4168} |
| `processes` | {'int': 4168} |
| `pssFallbackProcesses` | {'int': 4168} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

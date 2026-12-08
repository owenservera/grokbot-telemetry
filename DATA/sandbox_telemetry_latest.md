# sandbox_telemetry_parse — 2026-12-08 12:19:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2750712 lines=6090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6078 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6078} |
| `chromeGpuPssKb` | {'int': 6078} |
| `chromeOtherPssKb` | {'int': 6078} |
| `chromeProcesses` | {'int': 6078} |
| `chromeProfiles` | {'int': 6078} |
| `chromeRendererMaxPssKb` | {'int': 6078} |
| `chromeRendererPssKb` | {'int': 6078} |
| `chromeRenderers` | {'int': 6078} |
| `chromeTabs` | {'int': 6078} |
| `chromeTabsProbedProfiles` | {'int': 6078} |
| `chromeUtilityPssKb` | {'int': 6078} |
| `desktopPssKb` | {'int': 6078} |
| `hostPssKb` | {'int': 6078} |
| `kind` | {'str': 6078} |
| `memAvailableKb` | {'int': 6078} |
| `memTotalKb` | {'int': 6078} |
| `otherPssKb` | {'int': 6078} |
| `processes` | {'int': 6078} |
| `pssFallbackProcesses` | {'int': 6078} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

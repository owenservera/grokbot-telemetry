# sandbox_telemetry_parse — 2026-12-02 18:11:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=63684 lines=149
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 139 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 139} |
| `chromeGpuPssKb` | {'int': 139} |
| `chromeOtherPssKb` | {'int': 139} |
| `chromeProcesses` | {'int': 139} |
| `chromeProfiles` | {'int': 139} |
| `chromeRendererMaxPssKb` | {'int': 139} |
| `chromeRendererPssKb` | {'int': 139} |
| `chromeRenderers` | {'int': 139} |
| `chromeTabs` | {'int': 139} |
| `chromeTabsProbedProfiles` | {'int': 139} |
| `chromeUtilityPssKb` | {'int': 139} |
| `desktopPssKb` | {'int': 139} |
| `hostPssKb` | {'int': 139} |
| `kind` | {'str': 139} |
| `memAvailableKb` | {'int': 139} |
| `memTotalKb` | {'int': 139} |
| `otherPssKb` | {'int': 139} |
| `processes` | {'int': 139} |
| `pssFallbackProcesses` | {'int': 139} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

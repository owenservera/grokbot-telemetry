# sandbox_telemetry_parse — 2026-12-02 06:23:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2650557 lines=5867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5857 |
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
| `chromeBrowserPssKb` | {'int': 5857} |
| `chromeGpuPssKb` | {'int': 5857} |
| `chromeOtherPssKb` | {'int': 5857} |
| `chromeProcesses` | {'int': 5857} |
| `chromeProfiles` | {'int': 5857} |
| `chromeRendererMaxPssKb` | {'int': 5857} |
| `chromeRendererPssKb` | {'int': 5857} |
| `chromeRenderers` | {'int': 5857} |
| `chromeTabs` | {'int': 5857} |
| `chromeTabsProbedProfiles` | {'int': 5857} |
| `chromeUtilityPssKb` | {'int': 5857} |
| `desktopPssKb` | {'int': 5857} |
| `hostPssKb` | {'int': 5857} |
| `kind` | {'str': 5857} |
| `memAvailableKb` | {'int': 5857} |
| `memTotalKb` | {'int': 5857} |
| `otherPssKb` | {'int': 5857} |
| `processes` | {'int': 5857} |
| `pssFallbackProcesses` | {'int': 5857} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

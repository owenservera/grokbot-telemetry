# sandbox_telemetry_parse — 2026-12-03 05:30:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=290286 lines=650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 640 |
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
| `chromeBrowserPssKb` | {'int': 640} |
| `chromeGpuPssKb` | {'int': 640} |
| `chromeOtherPssKb` | {'int': 640} |
| `chromeProcesses` | {'int': 640} |
| `chromeProfiles` | {'int': 640} |
| `chromeRendererMaxPssKb` | {'int': 640} |
| `chromeRendererPssKb` | {'int': 640} |
| `chromeRenderers` | {'int': 640} |
| `chromeTabs` | {'int': 640} |
| `chromeTabsProbedProfiles` | {'int': 640} |
| `chromeUtilityPssKb` | {'int': 640} |
| `desktopPssKb` | {'int': 640} |
| `hostPssKb` | {'int': 640} |
| `kind` | {'str': 640} |
| `memAvailableKb` | {'int': 640} |
| `memTotalKb` | {'int': 640} |
| `otherPssKb` | {'int': 640} |
| `processes` | {'int': 640} |
| `pssFallbackProcesses` | {'int': 640} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

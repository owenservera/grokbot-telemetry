# sandbox_telemetry_parse — 2026-12-02 22:50:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=157766 lines=357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 347 |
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
| `chromeBrowserPssKb` | {'int': 347} |
| `chromeGpuPssKb` | {'int': 347} |
| `chromeOtherPssKb` | {'int': 347} |
| `chromeProcesses` | {'int': 347} |
| `chromeProfiles` | {'int': 347} |
| `chromeRendererMaxPssKb` | {'int': 347} |
| `chromeRendererPssKb` | {'int': 347} |
| `chromeRenderers` | {'int': 347} |
| `chromeTabs` | {'int': 347} |
| `chromeTabsProbedProfiles` | {'int': 347} |
| `chromeUtilityPssKb` | {'int': 347} |
| `desktopPssKb` | {'int': 347} |
| `hostPssKb` | {'int': 347} |
| `kind` | {'str': 347} |
| `memAvailableKb` | {'int': 347} |
| `memTotalKb` | {'int': 347} |
| `otherPssKb` | {'int': 347} |
| `processes` | {'int': 347} |
| `pssFallbackProcesses` | {'int': 347} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

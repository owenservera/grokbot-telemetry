# sandbox_telemetry_parse — 2026-12-02 22:04:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=137838 lines=313
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 303 |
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
| `chromeBrowserPssKb` | {'int': 303} |
| `chromeGpuPssKb` | {'int': 303} |
| `chromeOtherPssKb` | {'int': 303} |
| `chromeProcesses` | {'int': 303} |
| `chromeProfiles` | {'int': 303} |
| `chromeRendererMaxPssKb` | {'int': 303} |
| `chromeRendererPssKb` | {'int': 303} |
| `chromeRenderers` | {'int': 303} |
| `chromeTabs` | {'int': 303} |
| `chromeTabsProbedProfiles` | {'int': 303} |
| `chromeUtilityPssKb` | {'int': 303} |
| `desktopPssKb` | {'int': 303} |
| `hostPssKb` | {'int': 303} |
| `kind` | {'str': 303} |
| `memAvailableKb` | {'int': 303} |
| `memTotalKb` | {'int': 303} |
| `otherPssKb` | {'int': 303} |
| `processes` | {'int': 303} |
| `pssFallbackProcesses` | {'int': 303} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

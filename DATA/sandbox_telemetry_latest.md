# sandbox_telemetry_parse — 2026-12-02 20:10:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=98505 lines=226
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 216 |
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
| `chromeBrowserPssKb` | {'int': 216} |
| `chromeGpuPssKb` | {'int': 216} |
| `chromeOtherPssKb` | {'int': 216} |
| `chromeProcesses` | {'int': 216} |
| `chromeProfiles` | {'int': 216} |
| `chromeRendererMaxPssKb` | {'int': 216} |
| `chromeRendererPssKb` | {'int': 216} |
| `chromeRenderers` | {'int': 216} |
| `chromeTabs` | {'int': 216} |
| `chromeTabsProbedProfiles` | {'int': 216} |
| `chromeUtilityPssKb` | {'int': 216} |
| `desktopPssKb` | {'int': 216} |
| `hostPssKb` | {'int': 216} |
| `kind` | {'str': 216} |
| `memAvailableKb` | {'int': 216} |
| `memTotalKb` | {'int': 216} |
| `otherPssKb` | {'int': 216} |
| `processes` | {'int': 216} |
| `pssFallbackProcesses` | {'int': 216} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

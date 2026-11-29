# sandbox_telemetry_parse — 2026-11-29 05:10:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1226823 lines=2718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2710 |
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
| `chromeBrowserPssKb` | {'int': 2710} |
| `chromeGpuPssKb` | {'int': 2710} |
| `chromeOtherPssKb` | {'int': 2710} |
| `chromeProcesses` | {'int': 2710} |
| `chromeProfiles` | {'int': 2710} |
| `chromeRendererMaxPssKb` | {'int': 2710} |
| `chromeRendererPssKb` | {'int': 2710} |
| `chromeRenderers` | {'int': 2710} |
| `chromeTabs` | {'int': 2710} |
| `chromeTabsProbedProfiles` | {'int': 2710} |
| `chromeUtilityPssKb` | {'int': 2710} |
| `desktopPssKb` | {'int': 2710} |
| `hostPssKb` | {'int': 2710} |
| `kind` | {'str': 2710} |
| `memAvailableKb` | {'int': 2710} |
| `memTotalKb` | {'int': 2710} |
| `otherPssKb` | {'int': 2710} |
| `processes` | {'int': 2710} |
| `pssFallbackProcesses` | {'int': 2710} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-01 17:36:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2411355 lines=5338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5328 |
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
| `chromeBrowserPssKb` | {'int': 5328} |
| `chromeGpuPssKb` | {'int': 5328} |
| `chromeOtherPssKb` | {'int': 5328} |
| `chromeProcesses` | {'int': 5328} |
| `chromeProfiles` | {'int': 5328} |
| `chromeRendererMaxPssKb` | {'int': 5328} |
| `chromeRendererPssKb` | {'int': 5328} |
| `chromeRenderers` | {'int': 5328} |
| `chromeTabs` | {'int': 5328} |
| `chromeTabsProbedProfiles` | {'int': 5328} |
| `chromeUtilityPssKb` | {'int': 5328} |
| `desktopPssKb` | {'int': 5328} |
| `hostPssKb` | {'int': 5328} |
| `kind` | {'str': 5328} |
| `memAvailableKb` | {'int': 5328} |
| `memTotalKb` | {'int': 5328} |
| `otherPssKb` | {'int': 5328} |
| `processes` | {'int': 5328} |
| `pssFallbackProcesses` | {'int': 5328} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-01 00:30:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2089203 lines=4624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4616 |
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
| `chromeBrowserPssKb` | {'int': 4616} |
| `chromeGpuPssKb` | {'int': 4616} |
| `chromeOtherPssKb` | {'int': 4616} |
| `chromeProcesses` | {'int': 4616} |
| `chromeProfiles` | {'int': 4616} |
| `chromeRendererMaxPssKb` | {'int': 4616} |
| `chromeRendererPssKb` | {'int': 4616} |
| `chromeRenderers` | {'int': 4616} |
| `chromeTabs` | {'int': 4616} |
| `chromeTabsProbedProfiles` | {'int': 4616} |
| `chromeUtilityPssKb` | {'int': 4616} |
| `desktopPssKb` | {'int': 4616} |
| `hostPssKb` | {'int': 4616} |
| `kind` | {'str': 4616} |
| `memAvailableKb` | {'int': 4616} |
| `memTotalKb` | {'int': 4616} |
| `otherPssKb` | {'int': 4616} |
| `processes` | {'int': 4616} |
| `pssFallbackProcesses` | {'int': 4616} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

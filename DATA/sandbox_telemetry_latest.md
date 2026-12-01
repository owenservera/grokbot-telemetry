# sandbox_telemetry_parse — 2026-12-01 09:23:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2250635 lines=4981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4973 |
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
| `chromeBrowserPssKb` | {'int': 4973} |
| `chromeGpuPssKb` | {'int': 4973} |
| `chromeOtherPssKb` | {'int': 4973} |
| `chromeProcesses` | {'int': 4973} |
| `chromeProfiles` | {'int': 4973} |
| `chromeRendererMaxPssKb` | {'int': 4973} |
| `chromeRendererPssKb` | {'int': 4973} |
| `chromeRenderers` | {'int': 4973} |
| `chromeTabs` | {'int': 4973} |
| `chromeTabsProbedProfiles` | {'int': 4973} |
| `chromeUtilityPssKb` | {'int': 4973} |
| `desktopPssKb` | {'int': 4973} |
| `hostPssKb` | {'int': 4973} |
| `kind` | {'str': 4973} |
| `memAvailableKb` | {'int': 4973} |
| `memTotalKb` | {'int': 4973} |
| `otherPssKb` | {'int': 4973} |
| `processes` | {'int': 4973} |
| `pssFallbackProcesses` | {'int': 4973} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

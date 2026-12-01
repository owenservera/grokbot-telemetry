# sandbox_telemetry_parse — 2026-12-01 22:36:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2496802 lines=5527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5517 |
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
| `chromeBrowserPssKb` | {'int': 5517} |
| `chromeGpuPssKb` | {'int': 5517} |
| `chromeOtherPssKb` | {'int': 5517} |
| `chromeProcesses` | {'int': 5517} |
| `chromeProfiles` | {'int': 5517} |
| `chromeRendererMaxPssKb` | {'int': 5517} |
| `chromeRendererPssKb` | {'int': 5517} |
| `chromeRenderers` | {'int': 5517} |
| `chromeTabs` | {'int': 5517} |
| `chromeTabsProbedProfiles` | {'int': 5517} |
| `chromeUtilityPssKb` | {'int': 5517} |
| `desktopPssKb` | {'int': 5517} |
| `hostPssKb` | {'int': 5517} |
| `kind` | {'str': 5517} |
| `memAvailableKb` | {'int': 5517} |
| `memTotalKb` | {'int': 5517} |
| `otherPssKb` | {'int': 5517} |
| `processes` | {'int': 5517} |
| `pssFallbackProcesses` | {'int': 5517} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

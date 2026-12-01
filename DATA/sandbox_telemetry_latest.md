# sandbox_telemetry_parse — 2026-12-02 00:41:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2538423 lines=5619
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5609 |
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
| `chromeBrowserPssKb` | {'int': 5609} |
| `chromeGpuPssKb` | {'int': 5609} |
| `chromeOtherPssKb` | {'int': 5609} |
| `chromeProcesses` | {'int': 5609} |
| `chromeProfiles` | {'int': 5609} |
| `chromeRendererMaxPssKb` | {'int': 5609} |
| `chromeRendererPssKb` | {'int': 5609} |
| `chromeRenderers` | {'int': 5609} |
| `chromeTabs` | {'int': 5609} |
| `chromeTabsProbedProfiles` | {'int': 5609} |
| `chromeUtilityPssKb` | {'int': 5609} |
| `desktopPssKb` | {'int': 5609} |
| `hostPssKb` | {'int': 5609} |
| `kind` | {'str': 5609} |
| `memAvailableKb` | {'int': 5609} |
| `memTotalKb` | {'int': 5609} |
| `otherPssKb` | {'int': 5609} |
| `processes` | {'int': 5609} |
| `pssFallbackProcesses` | {'int': 5609} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

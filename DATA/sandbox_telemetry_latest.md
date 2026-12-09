# sandbox_telemetry_parse — 2026-12-10 00:45:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3461323 lines=7664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7648 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7648} |
| `chromeGpuPssKb` | {'int': 7648} |
| `chromeOtherPssKb` | {'int': 7648} |
| `chromeProcesses` | {'int': 7648} |
| `chromeProfiles` | {'int': 7648} |
| `chromeRendererMaxPssKb` | {'int': 7648} |
| `chromeRendererPssKb` | {'int': 7648} |
| `chromeRenderers` | {'int': 7648} |
| `chromeTabs` | {'int': 7648} |
| `chromeTabsProbedProfiles` | {'int': 7648} |
| `chromeUtilityPssKb` | {'int': 7648} |
| `desktopPssKb` | {'int': 7648} |
| `hostPssKb` | {'int': 7648} |
| `kind` | {'str': 7648} |
| `memAvailableKb` | {'int': 7648} |
| `memTotalKb` | {'int': 7648} |
| `otherPssKb` | {'int': 7648} |
| `processes` | {'int': 7648} |
| `pssFallbackProcesses` | {'int': 7648} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

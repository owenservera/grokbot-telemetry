# sandbox_telemetry_parse — 2026-12-02 09:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2716570 lines=6013
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6003 |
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
| `chromeBrowserPssKb` | {'int': 6003} |
| `chromeGpuPssKb` | {'int': 6003} |
| `chromeOtherPssKb` | {'int': 6003} |
| `chromeProcesses` | {'int': 6003} |
| `chromeProfiles` | {'int': 6003} |
| `chromeRendererMaxPssKb` | {'int': 6003} |
| `chromeRendererPssKb` | {'int': 6003} |
| `chromeRenderers` | {'int': 6003} |
| `chromeTabs` | {'int': 6003} |
| `chromeTabsProbedProfiles` | {'int': 6003} |
| `chromeUtilityPssKb` | {'int': 6003} |
| `desktopPssKb` | {'int': 6003} |
| `hostPssKb` | {'int': 6003} |
| `kind` | {'str': 6003} |
| `memAvailableKb` | {'int': 6003} |
| `memTotalKb` | {'int': 6003} |
| `otherPssKb` | {'int': 6003} |
| `processes` | {'int': 6003} |
| `pssFallbackProcesses` | {'int': 6003} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

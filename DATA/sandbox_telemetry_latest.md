# sandbox_telemetry_parse — 2026-12-02 17:28:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=46479 lines=111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 101 |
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
| `chromeBrowserPssKb` | {'int': 101} |
| `chromeGpuPssKb` | {'int': 101} |
| `chromeOtherPssKb` | {'int': 101} |
| `chromeProcesses` | {'int': 101} |
| `chromeProfiles` | {'int': 101} |
| `chromeRendererMaxPssKb` | {'int': 101} |
| `chromeRendererPssKb` | {'int': 101} |
| `chromeRenderers` | {'int': 101} |
| `chromeTabs` | {'int': 101} |
| `chromeTabsProbedProfiles` | {'int': 101} |
| `chromeUtilityPssKb` | {'int': 101} |
| `desktopPssKb` | {'int': 101} |
| `hostPssKb` | {'int': 101} |
| `kind` | {'str': 101} |
| `memAvailableKb` | {'int': 101} |
| `memTotalKb` | {'int': 101} |
| `otherPssKb` | {'int': 101} |
| `processes` | {'int': 101} |
| `pssFallbackProcesses` | {'int': 101} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

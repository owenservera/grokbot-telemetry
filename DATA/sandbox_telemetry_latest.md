# sandbox_telemetry_parse — 2026-12-02 01:11:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2547013 lines=5638
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5628 |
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
| `chromeBrowserPssKb` | {'int': 5628} |
| `chromeGpuPssKb` | {'int': 5628} |
| `chromeOtherPssKb` | {'int': 5628} |
| `chromeProcesses` | {'int': 5628} |
| `chromeProfiles` | {'int': 5628} |
| `chromeRendererMaxPssKb` | {'int': 5628} |
| `chromeRendererPssKb` | {'int': 5628} |
| `chromeRenderers` | {'int': 5628} |
| `chromeTabs` | {'int': 5628} |
| `chromeTabsProbedProfiles` | {'int': 5628} |
| `chromeUtilityPssKb` | {'int': 5628} |
| `desktopPssKb` | {'int': 5628} |
| `hostPssKb` | {'int': 5628} |
| `kind` | {'str': 5628} |
| `memAvailableKb` | {'int': 5628} |
| `memTotalKb` | {'int': 5628} |
| `otherPssKb` | {'int': 5628} |
| `processes` | {'int': 5628} |
| `pssFallbackProcesses` | {'int': 5628} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

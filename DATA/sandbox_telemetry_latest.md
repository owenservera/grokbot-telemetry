# sandbox_telemetry_parse — 2026-12-05 17:29:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1411511 lines=3131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3119 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3119} |
| `chromeGpuPssKb` | {'int': 3119} |
| `chromeOtherPssKb` | {'int': 3119} |
| `chromeProcesses` | {'int': 3119} |
| `chromeProfiles` | {'int': 3119} |
| `chromeRendererMaxPssKb` | {'int': 3119} |
| `chromeRendererPssKb` | {'int': 3119} |
| `chromeRenderers` | {'int': 3119} |
| `chromeTabs` | {'int': 3119} |
| `chromeTabsProbedProfiles` | {'int': 3119} |
| `chromeUtilityPssKb` | {'int': 3119} |
| `desktopPssKb` | {'int': 3119} |
| `hostPssKb` | {'int': 3119} |
| `kind` | {'str': 3119} |
| `memAvailableKb` | {'int': 3119} |
| `memTotalKb` | {'int': 3119} |
| `otherPssKb` | {'int': 3119} |
| `processes` | {'int': 3119} |
| `pssFallbackProcesses` | {'int': 3119} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

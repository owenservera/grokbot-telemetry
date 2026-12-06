# sandbox_telemetry_parse — 2026-12-06 15:36:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1825812 lines=4047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4035 |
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
| `chromeBrowserPssKb` | {'int': 4035} |
| `chromeGpuPssKb` | {'int': 4035} |
| `chromeOtherPssKb` | {'int': 4035} |
| `chromeProcesses` | {'int': 4035} |
| `chromeProfiles` | {'int': 4035} |
| `chromeRendererMaxPssKb` | {'int': 4035} |
| `chromeRendererPssKb` | {'int': 4035} |
| `chromeRenderers` | {'int': 4035} |
| `chromeTabs` | {'int': 4035} |
| `chromeTabsProbedProfiles` | {'int': 4035} |
| `chromeUtilityPssKb` | {'int': 4035} |
| `desktopPssKb` | {'int': 4035} |
| `hostPssKb` | {'int': 4035} |
| `kind` | {'str': 4035} |
| `memAvailableKb` | {'int': 4035} |
| `memTotalKb` | {'int': 4035} |
| `otherPssKb` | {'int': 4035} |
| `processes` | {'int': 4035} |
| `pssFallbackProcesses` | {'int': 4035} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-07 06:11:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2114136 lines=4684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4672 |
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
| `chromeBrowserPssKb` | {'int': 4672} |
| `chromeGpuPssKb` | {'int': 4672} |
| `chromeOtherPssKb` | {'int': 4672} |
| `chromeProcesses` | {'int': 4672} |
| `chromeProfiles` | {'int': 4672} |
| `chromeRendererMaxPssKb` | {'int': 4672} |
| `chromeRendererPssKb` | {'int': 4672} |
| `chromeRenderers` | {'int': 4672} |
| `chromeTabs` | {'int': 4672} |
| `chromeTabsProbedProfiles` | {'int': 4672} |
| `chromeUtilityPssKb` | {'int': 4672} |
| `desktopPssKb` | {'int': 4672} |
| `hostPssKb` | {'int': 4672} |
| `kind` | {'str': 4672} |
| `memAvailableKb` | {'int': 4672} |
| `memTotalKb` | {'int': 4672} |
| `otherPssKb` | {'int': 4672} |
| `processes` | {'int': 4672} |
| `pssFallbackProcesses` | {'int': 4672} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

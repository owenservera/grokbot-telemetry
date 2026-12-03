# sandbox_telemetry_parse — 2026-12-03 04:33:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=272197 lines=610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 600 |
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
| `chromeBrowserPssKb` | {'int': 600} |
| `chromeGpuPssKb` | {'int': 600} |
| `chromeOtherPssKb` | {'int': 600} |
| `chromeProcesses` | {'int': 600} |
| `chromeProfiles` | {'int': 600} |
| `chromeRendererMaxPssKb` | {'int': 600} |
| `chromeRendererPssKb` | {'int': 600} |
| `chromeRenderers` | {'int': 600} |
| `chromeTabs` | {'int': 600} |
| `chromeTabsProbedProfiles` | {'int': 600} |
| `chromeUtilityPssKb` | {'int': 600} |
| `desktopPssKb` | {'int': 600} |
| `hostPssKb` | {'int': 600} |
| `kind` | {'str': 600} |
| `memAvailableKb` | {'int': 600} |
| `memTotalKb` | {'int': 600} |
| `otherPssKb` | {'int': 600} |
| `processes` | {'int': 600} |
| `pssFallbackProcesses` | {'int': 600} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

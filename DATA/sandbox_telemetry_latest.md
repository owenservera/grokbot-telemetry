# sandbox_telemetry_parse — 2026-12-07 02:53:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2050304 lines=4543
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4531 |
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
| `chromeBrowserPssKb` | {'int': 4531} |
| `chromeGpuPssKb` | {'int': 4531} |
| `chromeOtherPssKb` | {'int': 4531} |
| `chromeProcesses` | {'int': 4531} |
| `chromeProfiles` | {'int': 4531} |
| `chromeRendererMaxPssKb` | {'int': 4531} |
| `chromeRendererPssKb` | {'int': 4531} |
| `chromeRenderers` | {'int': 4531} |
| `chromeTabs` | {'int': 4531} |
| `chromeTabsProbedProfiles` | {'int': 4531} |
| `chromeUtilityPssKb` | {'int': 4531} |
| `desktopPssKb` | {'int': 4531} |
| `hostPssKb` | {'int': 4531} |
| `kind` | {'str': 4531} |
| `memAvailableKb` | {'int': 4531} |
| `memTotalKb` | {'int': 4531} |
| `otherPssKb` | {'int': 4531} |
| `processes` | {'int': 4531} |
| `pssFallbackProcesses` | {'int': 4531} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

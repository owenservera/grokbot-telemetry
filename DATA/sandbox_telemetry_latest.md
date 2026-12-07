# sandbox_telemetry_parse — 2026-12-07 16:22:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2331082 lines=5163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5151 |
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
| `chromeBrowserPssKb` | {'int': 5151} |
| `chromeGpuPssKb` | {'int': 5151} |
| `chromeOtherPssKb` | {'int': 5151} |
| `chromeProcesses` | {'int': 5151} |
| `chromeProfiles` | {'int': 5151} |
| `chromeRendererMaxPssKb` | {'int': 5151} |
| `chromeRendererPssKb` | {'int': 5151} |
| `chromeRenderers` | {'int': 5151} |
| `chromeTabs` | {'int': 5151} |
| `chromeTabsProbedProfiles` | {'int': 5151} |
| `chromeUtilityPssKb` | {'int': 5151} |
| `desktopPssKb` | {'int': 5151} |
| `hostPssKb` | {'int': 5151} |
| `kind` | {'str': 5151} |
| `memAvailableKb` | {'int': 5151} |
| `memTotalKb` | {'int': 5151} |
| `otherPssKb` | {'int': 5151} |
| `processes` | {'int': 5151} |
| `pssFallbackProcesses` | {'int': 5151} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

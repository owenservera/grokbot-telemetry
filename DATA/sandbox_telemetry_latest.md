# sandbox_telemetry_parse — 2026-12-05 11:01:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1295743 lines=2875
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2863 |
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
| `chromeBrowserPssKb` | {'int': 2863} |
| `chromeGpuPssKb` | {'int': 2863} |
| `chromeOtherPssKb` | {'int': 2863} |
| `chromeProcesses` | {'int': 2863} |
| `chromeProfiles` | {'int': 2863} |
| `chromeRendererMaxPssKb` | {'int': 2863} |
| `chromeRendererPssKb` | {'int': 2863} |
| `chromeRenderers` | {'int': 2863} |
| `chromeTabs` | {'int': 2863} |
| `chromeTabsProbedProfiles` | {'int': 2863} |
| `chromeUtilityPssKb` | {'int': 2863} |
| `desktopPssKb` | {'int': 2863} |
| `hostPssKb` | {'int': 2863} |
| `kind` | {'str': 2863} |
| `memAvailableKb` | {'int': 2863} |
| `memTotalKb` | {'int': 2863} |
| `otherPssKb` | {'int': 2863} |
| `processes` | {'int': 2863} |
| `pssFallbackProcesses` | {'int': 2863} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

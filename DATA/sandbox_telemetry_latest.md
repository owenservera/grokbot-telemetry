# sandbox_telemetry_parse — 2026-12-01 04:50:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2173778 lines=4811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4803 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4803} |
| `chromeGpuPssKb` | {'int': 4803} |
| `chromeOtherPssKb` | {'int': 4803} |
| `chromeProcesses` | {'int': 4803} |
| `chromeProfiles` | {'int': 4803} |
| `chromeRendererMaxPssKb` | {'int': 4803} |
| `chromeRendererPssKb` | {'int': 4803} |
| `chromeRenderers` | {'int': 4803} |
| `chromeTabs` | {'int': 4803} |
| `chromeTabsProbedProfiles` | {'int': 4803} |
| `chromeUtilityPssKb` | {'int': 4803} |
| `desktopPssKb` | {'int': 4803} |
| `hostPssKb` | {'int': 4803} |
| `kind` | {'str': 4803} |
| `memAvailableKb` | {'int': 4803} |
| `memTotalKb` | {'int': 4803} |
| `otherPssKb` | {'int': 4803} |
| `processes` | {'int': 4803} |
| `pssFallbackProcesses` | {'int': 4803} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

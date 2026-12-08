# sandbox_telemetry_parse — 2026-12-08 15:10:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2804530 lines=6209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6197 |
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
| `chromeBrowserPssKb` | {'int': 6197} |
| `chromeGpuPssKb` | {'int': 6197} |
| `chromeOtherPssKb` | {'int': 6197} |
| `chromeProcesses` | {'int': 6197} |
| `chromeProfiles` | {'int': 6197} |
| `chromeRendererMaxPssKb` | {'int': 6197} |
| `chromeRendererPssKb` | {'int': 6197} |
| `chromeRenderers` | {'int': 6197} |
| `chromeTabs` | {'int': 6197} |
| `chromeTabsProbedProfiles` | {'int': 6197} |
| `chromeUtilityPssKb` | {'int': 6197} |
| `desktopPssKb` | {'int': 6197} |
| `hostPssKb` | {'int': 6197} |
| `kind` | {'str': 6197} |
| `memAvailableKb` | {'int': 6197} |
| `memTotalKb` | {'int': 6197} |
| `otherPssKb` | {'int': 6197} |
| `processes` | {'int': 6197} |
| `pssFallbackProcesses` | {'int': 6197} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

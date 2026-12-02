# sandbox_telemetry_parse — 2026-12-02 14:38:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2810633 lines=6221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6211 |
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
| `chromeBrowserPssKb` | {'int': 6211} |
| `chromeGpuPssKb` | {'int': 6211} |
| `chromeOtherPssKb` | {'int': 6211} |
| `chromeProcesses` | {'int': 6211} |
| `chromeProfiles` | {'int': 6211} |
| `chromeRendererMaxPssKb` | {'int': 6211} |
| `chromeRendererPssKb` | {'int': 6211} |
| `chromeRenderers` | {'int': 6211} |
| `chromeTabs` | {'int': 6211} |
| `chromeTabsProbedProfiles` | {'int': 6211} |
| `chromeUtilityPssKb` | {'int': 6211} |
| `desktopPssKb` | {'int': 6211} |
| `hostPssKb` | {'int': 6211} |
| `kind` | {'str': 6211} |
| `memAvailableKb` | {'int': 6211} |
| `memTotalKb` | {'int': 6211} |
| `otherPssKb` | {'int': 6211} |
| `processes` | {'int': 6211} |
| `pssFallbackProcesses` | {'int': 6211} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-01 18:21:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2422207 lines=5362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5352 |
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
| `chromeBrowserPssKb` | {'int': 5352} |
| `chromeGpuPssKb` | {'int': 5352} |
| `chromeOtherPssKb` | {'int': 5352} |
| `chromeProcesses` | {'int': 5352} |
| `chromeProfiles` | {'int': 5352} |
| `chromeRendererMaxPssKb` | {'int': 5352} |
| `chromeRendererPssKb` | {'int': 5352} |
| `chromeRenderers` | {'int': 5352} |
| `chromeTabs` | {'int': 5352} |
| `chromeTabsProbedProfiles` | {'int': 5352} |
| `chromeUtilityPssKb` | {'int': 5352} |
| `desktopPssKb` | {'int': 5352} |
| `hostPssKb` | {'int': 5352} |
| `kind` | {'str': 5352} |
| `memAvailableKb` | {'int': 5352} |
| `memTotalKb` | {'int': 5352} |
| `otherPssKb` | {'int': 5352} |
| `processes` | {'int': 5352} |
| `pssFallbackProcesses` | {'int': 5352} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

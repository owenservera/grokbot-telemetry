# sandbox_telemetry_parse — 2026-12-06 19:39:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1910009 lines=4233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4221 |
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
| `chromeBrowserPssKb` | {'int': 4221} |
| `chromeGpuPssKb` | {'int': 4221} |
| `chromeOtherPssKb` | {'int': 4221} |
| `chromeProcesses` | {'int': 4221} |
| `chromeProfiles` | {'int': 4221} |
| `chromeRendererMaxPssKb` | {'int': 4221} |
| `chromeRendererPssKb` | {'int': 4221} |
| `chromeRenderers` | {'int': 4221} |
| `chromeTabs` | {'int': 4221} |
| `chromeTabsProbedProfiles` | {'int': 4221} |
| `chromeUtilityPssKb` | {'int': 4221} |
| `desktopPssKb` | {'int': 4221} |
| `hostPssKb` | {'int': 4221} |
| `kind` | {'str': 4221} |
| `memAvailableKb` | {'int': 4221} |
| `memTotalKb` | {'int': 4221} |
| `otherPssKb` | {'int': 4221} |
| `processes` | {'int': 4221} |
| `pssFallbackProcesses` | {'int': 4221} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

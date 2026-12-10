# sandbox_telemetry_parse — 2026-12-10 02:32:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3495690 lines=7740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7724 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7724} |
| `chromeGpuPssKb` | {'int': 7724} |
| `chromeOtherPssKb` | {'int': 7724} |
| `chromeProcesses` | {'int': 7724} |
| `chromeProfiles` | {'int': 7724} |
| `chromeRendererMaxPssKb` | {'int': 7724} |
| `chromeRendererPssKb` | {'int': 7724} |
| `chromeRenderers` | {'int': 7724} |
| `chromeTabs` | {'int': 7724} |
| `chromeTabsProbedProfiles` | {'int': 7724} |
| `chromeUtilityPssKb` | {'int': 7724} |
| `desktopPssKb` | {'int': 7724} |
| `hostPssKb` | {'int': 7724} |
| `kind` | {'str': 7724} |
| `memAvailableKb` | {'int': 7724} |
| `memTotalKb` | {'int': 7724} |
| `otherPssKb` | {'int': 7724} |
| `processes` | {'int': 7724} |
| `pssFallbackProcesses` | {'int': 7724} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

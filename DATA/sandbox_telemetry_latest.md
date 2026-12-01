# sandbox_telemetry_parse — 2026-12-02 00:08:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2529383 lines=5599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5589 |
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
| `chromeBrowserPssKb` | {'int': 5589} |
| `chromeGpuPssKb` | {'int': 5589} |
| `chromeOtherPssKb` | {'int': 5589} |
| `chromeProcesses` | {'int': 5589} |
| `chromeProfiles` | {'int': 5589} |
| `chromeRendererMaxPssKb` | {'int': 5589} |
| `chromeRendererPssKb` | {'int': 5589} |
| `chromeRenderers` | {'int': 5589} |
| `chromeTabs` | {'int': 5589} |
| `chromeTabsProbedProfiles` | {'int': 5589} |
| `chromeUtilityPssKb` | {'int': 5589} |
| `desktopPssKb` | {'int': 5589} |
| `hostPssKb` | {'int': 5589} |
| `kind` | {'str': 5589} |
| `memAvailableKb` | {'int': 5589} |
| `memTotalKb` | {'int': 5589} |
| `otherPssKb` | {'int': 5589} |
| `processes` | {'int': 5589} |
| `pssFallbackProcesses` | {'int': 5589} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

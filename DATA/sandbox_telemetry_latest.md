# sandbox_telemetry_parse — 2026-12-01 18:53:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2430795 lines=5381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5371 |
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
| `chromeBrowserPssKb` | {'int': 5371} |
| `chromeGpuPssKb` | {'int': 5371} |
| `chromeOtherPssKb` | {'int': 5371} |
| `chromeProcesses` | {'int': 5371} |
| `chromeProfiles` | {'int': 5371} |
| `chromeRendererMaxPssKb` | {'int': 5371} |
| `chromeRendererPssKb` | {'int': 5371} |
| `chromeRenderers` | {'int': 5371} |
| `chromeTabs` | {'int': 5371} |
| `chromeTabsProbedProfiles` | {'int': 5371} |
| `chromeUtilityPssKb` | {'int': 5371} |
| `desktopPssKb` | {'int': 5371} |
| `hostPssKb` | {'int': 5371} |
| `kind` | {'str': 5371} |
| `memAvailableKb` | {'int': 5371} |
| `memTotalKb` | {'int': 5371} |
| `otherPssKb` | {'int': 5371} |
| `processes` | {'int': 5371} |
| `pssFallbackProcesses` | {'int': 5371} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-10 11:37:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3689869 lines=8169
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8153 |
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
| `chromeBrowserPssKb` | {'int': 8153} |
| `chromeGpuPssKb` | {'int': 8153} |
| `chromeOtherPssKb` | {'int': 8153} |
| `chromeProcesses` | {'int': 8153} |
| `chromeProfiles` | {'int': 8153} |
| `chromeRendererMaxPssKb` | {'int': 8153} |
| `chromeRendererPssKb` | {'int': 8153} |
| `chromeRenderers` | {'int': 8153} |
| `chromeTabs` | {'int': 8153} |
| `chromeTabsProbedProfiles` | {'int': 8153} |
| `chromeUtilityPssKb` | {'int': 8153} |
| `desktopPssKb` | {'int': 8153} |
| `hostPssKb` | {'int': 8153} |
| `kind` | {'str': 8153} |
| `memAvailableKb` | {'int': 8153} |
| `memTotalKb` | {'int': 8153} |
| `otherPssKb` | {'int': 8153} |
| `processes` | {'int': 8153} |
| `pssFallbackProcesses` | {'int': 8153} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-05 09:13:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1265896 lines=2809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2797 |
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
| `chromeBrowserPssKb` | {'int': 2797} |
| `chromeGpuPssKb` | {'int': 2797} |
| `chromeOtherPssKb` | {'int': 2797} |
| `chromeProcesses` | {'int': 2797} |
| `chromeProfiles` | {'int': 2797} |
| `chromeRendererMaxPssKb` | {'int': 2797} |
| `chromeRendererPssKb` | {'int': 2797} |
| `chromeRenderers` | {'int': 2797} |
| `chromeTabs` | {'int': 2797} |
| `chromeTabsProbedProfiles` | {'int': 2797} |
| `chromeUtilityPssKb` | {'int': 2797} |
| `desktopPssKb` | {'int': 2797} |
| `hostPssKb` | {'int': 2797} |
| `kind` | {'str': 2797} |
| `memAvailableKb` | {'int': 2797} |
| `memTotalKb` | {'int': 2797} |
| `otherPssKb` | {'int': 2797} |
| `processes` | {'int': 2797} |
| `pssFallbackProcesses` | {'int': 2797} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

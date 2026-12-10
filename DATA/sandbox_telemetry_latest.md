# sandbox_telemetry_parse — 2026-12-10 02:48:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3502027 lines=7754
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7738 |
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
| `chromeBrowserPssKb` | {'int': 7738} |
| `chromeGpuPssKb` | {'int': 7738} |
| `chromeOtherPssKb` | {'int': 7738} |
| `chromeProcesses` | {'int': 7738} |
| `chromeProfiles` | {'int': 7738} |
| `chromeRendererMaxPssKb` | {'int': 7738} |
| `chromeRendererPssKb` | {'int': 7738} |
| `chromeRenderers` | {'int': 7738} |
| `chromeTabs` | {'int': 7738} |
| `chromeTabsProbedProfiles` | {'int': 7738} |
| `chromeUtilityPssKb` | {'int': 7738} |
| `desktopPssKb` | {'int': 7738} |
| `hostPssKb` | {'int': 7738} |
| `kind` | {'str': 7738} |
| `memAvailableKb` | {'int': 7738} |
| `memTotalKb` | {'int': 7738} |
| `otherPssKb` | {'int': 7738} |
| `processes` | {'int': 7738} |
| `pssFallbackProcesses` | {'int': 7738} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

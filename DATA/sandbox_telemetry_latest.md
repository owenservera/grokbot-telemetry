# sandbox_telemetry_parse — 2026-12-10 14:19:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3744219 lines=8289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8273 |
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
| `chromeBrowserPssKb` | {'int': 8273} |
| `chromeGpuPssKb` | {'int': 8273} |
| `chromeOtherPssKb` | {'int': 8273} |
| `chromeProcesses` | {'int': 8273} |
| `chromeProfiles` | {'int': 8273} |
| `chromeRendererMaxPssKb` | {'int': 8273} |
| `chromeRendererPssKb` | {'int': 8273} |
| `chromeRenderers` | {'int': 8273} |
| `chromeTabs` | {'int': 8273} |
| `chromeTabsProbedProfiles` | {'int': 8273} |
| `chromeUtilityPssKb` | {'int': 8273} |
| `desktopPssKb` | {'int': 8273} |
| `hostPssKb` | {'int': 8273} |
| `kind` | {'str': 8273} |
| `memAvailableKb` | {'int': 8273} |
| `memTotalKb` | {'int': 8273} |
| `otherPssKb` | {'int': 8273} |
| `processes` | {'int': 8273} |
| `pssFallbackProcesses` | {'int': 8273} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

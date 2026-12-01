# sandbox_telemetry_parse — 2026-12-02 00:38:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2537519 lines=5617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5607 |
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
| `chromeBrowserPssKb` | {'int': 5607} |
| `chromeGpuPssKb` | {'int': 5607} |
| `chromeOtherPssKb` | {'int': 5607} |
| `chromeProcesses` | {'int': 5607} |
| `chromeProfiles` | {'int': 5607} |
| `chromeRendererMaxPssKb` | {'int': 5607} |
| `chromeRendererPssKb` | {'int': 5607} |
| `chromeRenderers` | {'int': 5607} |
| `chromeTabs` | {'int': 5607} |
| `chromeTabsProbedProfiles` | {'int': 5607} |
| `chromeUtilityPssKb` | {'int': 5607} |
| `desktopPssKb` | {'int': 5607} |
| `hostPssKb` | {'int': 5607} |
| `kind` | {'str': 5607} |
| `memAvailableKb` | {'int': 5607} |
| `memTotalKb` | {'int': 5607} |
| `otherPssKb` | {'int': 5607} |
| `processes` | {'int': 5607} |
| `pssFallbackProcesses` | {'int': 5607} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

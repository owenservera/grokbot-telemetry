# sandbox_telemetry_parse — 2026-12-01 17:35:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2410902 lines=5337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5327 |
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
| `chromeBrowserPssKb` | {'int': 5327} |
| `chromeGpuPssKb` | {'int': 5327} |
| `chromeOtherPssKb` | {'int': 5327} |
| `chromeProcesses` | {'int': 5327} |
| `chromeProfiles` | {'int': 5327} |
| `chromeRendererMaxPssKb` | {'int': 5327} |
| `chromeRendererPssKb` | {'int': 5327} |
| `chromeRenderers` | {'int': 5327} |
| `chromeTabs` | {'int': 5327} |
| `chromeTabsProbedProfiles` | {'int': 5327} |
| `chromeUtilityPssKb` | {'int': 5327} |
| `desktopPssKb` | {'int': 5327} |
| `hostPssKb` | {'int': 5327} |
| `kind` | {'str': 5327} |
| `memAvailableKb` | {'int': 5327} |
| `memTotalKb` | {'int': 5327} |
| `otherPssKb` | {'int': 5327} |
| `processes` | {'int': 5327} |
| `pssFallbackProcesses` | {'int': 5327} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

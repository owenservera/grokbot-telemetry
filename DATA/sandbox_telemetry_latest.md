# sandbox_telemetry_parse — 2026-12-06 19:08:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1899161 lines=4209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4197 |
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
| `chromeBrowserPssKb` | {'int': 4197} |
| `chromeGpuPssKb` | {'int': 4197} |
| `chromeOtherPssKb` | {'int': 4197} |
| `chromeProcesses` | {'int': 4197} |
| `chromeProfiles` | {'int': 4197} |
| `chromeRendererMaxPssKb` | {'int': 4197} |
| `chromeRendererPssKb` | {'int': 4197} |
| `chromeRenderers` | {'int': 4197} |
| `chromeTabs` | {'int': 4197} |
| `chromeTabsProbedProfiles` | {'int': 4197} |
| `chromeUtilityPssKb` | {'int': 4197} |
| `desktopPssKb` | {'int': 4197} |
| `hostPssKb` | {'int': 4197} |
| `kind` | {'str': 4197} |
| `memAvailableKb` | {'int': 4197} |
| `memTotalKb` | {'int': 4197} |
| `otherPssKb` | {'int': 4197} |
| `processes` | {'int': 4197} |
| `pssFallbackProcesses` | {'int': 4197} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

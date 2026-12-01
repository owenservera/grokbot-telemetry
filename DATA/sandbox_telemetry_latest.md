# sandbox_telemetry_parse — 2026-12-01 20:28:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2460630 lines=5447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5437 |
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
| `chromeBrowserPssKb` | {'int': 5437} |
| `chromeGpuPssKb` | {'int': 5437} |
| `chromeOtherPssKb` | {'int': 5437} |
| `chromeProcesses` | {'int': 5437} |
| `chromeProfiles` | {'int': 5437} |
| `chromeRendererMaxPssKb` | {'int': 5437} |
| `chromeRendererPssKb` | {'int': 5437} |
| `chromeRenderers` | {'int': 5437} |
| `chromeTabs` | {'int': 5437} |
| `chromeTabsProbedProfiles` | {'int': 5437} |
| `chromeUtilityPssKb` | {'int': 5437} |
| `desktopPssKb` | {'int': 5437} |
| `hostPssKb` | {'int': 5437} |
| `kind` | {'str': 5437} |
| `memAvailableKb` | {'int': 5437} |
| `memTotalKb` | {'int': 5437} |
| `otherPssKb` | {'int': 5437} |
| `processes` | {'int': 5437} |
| `pssFallbackProcesses` | {'int': 5437} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

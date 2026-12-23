# sandbox_telemetry_parse — 2026-12-23 05:04:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8231324 lines=17856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8029 |
| `process_role_sample` | 8029 |
| `store_fuse_start` | 1786 |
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
| `chromeBrowserPssKb` | {'int': 8029} |
| `chromeGpuPssKb` | {'int': 8029} |
| `chromeOtherPssKb` | {'int': 8029} |
| `chromeProcesses` | {'int': 8029} |
| `chromeProfiles` | {'int': 8029} |
| `chromeRendererMaxPssKb` | {'int': 8029} |
| `chromeRendererPssKb` | {'int': 8029} |
| `chromeRenderers` | {'int': 8029} |
| `chromeTabs` | {'int': 8029} |
| `chromeTabsProbedProfiles` | {'int': 8029} |
| `chromeUtilityPssKb` | {'int': 8029} |
| `desktopPssKb` | {'int': 8029} |
| `hostPssKb` | {'int': 8029} |
| `kind` | {'str': 8029} |
| `memAvailableKb` | {'int': 8029} |
| `memTotalKb` | {'int': 8029} |
| `otherPssKb` | {'int': 8029} |
| `processes` | {'int': 8029} |
| `pssFallbackProcesses` | {'int': 8029} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8029} |
| `boundedLogPssKb` | {'int': 8029} |
| `boxNodeOtherPssKb` | {'int': 8029} |
| `cookiePersistPssKb` | {'int': 8029} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8029} |
| `execDaemonWindowProcesses` | {'int': 8029} |
| `execDaemonWindowPssKb` | {'int': 8029} |
| `kind` | {'str': 8029} |
| `playwrightServerPssKb` | {'int': 8029} |
| `playwrightWorkerPssKb` | {'int': 8029} |
| `sandHostPssKb` | {'int': 8029} |
| `sessionSyncPssKb` | {'int': 8029} |
| `supervisorPssKb` | {'int': 8029} |
| `uaGovernorPssKb` | {'int': 8029} |
| `unrecognizedNodeProcesses` | {'int': 8029} |
| `unrecognizedNodePssKb` | {'int': 8029} |
| `webBotAuthPssKb` | {'int': 8029} |
| `windowRouterPssKb` | {'int': 8029} |
| `xfcePanelPssKb` | {'int': 8029} |
| `xvfbPssKb` | {'int': 8029} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1786} |
| `kind` | {'str': 1786} |
| `source` | {'str': 1786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8029 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

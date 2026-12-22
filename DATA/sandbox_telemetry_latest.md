# sandbox_telemetry_parse — 2026-12-22 22:20:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7949817 lines=17249
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7755 |
| `process_role_sample` | 7755 |
| `store_fuse_start` | 1727 |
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
| `chromeBrowserPssKb` | {'int': 7755} |
| `chromeGpuPssKb` | {'int': 7755} |
| `chromeOtherPssKb` | {'int': 7755} |
| `chromeProcesses` | {'int': 7755} |
| `chromeProfiles` | {'int': 7755} |
| `chromeRendererMaxPssKb` | {'int': 7755} |
| `chromeRendererPssKb` | {'int': 7755} |
| `chromeRenderers` | {'int': 7755} |
| `chromeTabs` | {'int': 7755} |
| `chromeTabsProbedProfiles` | {'int': 7755} |
| `chromeUtilityPssKb` | {'int': 7755} |
| `desktopPssKb` | {'int': 7755} |
| `hostPssKb` | {'int': 7755} |
| `kind` | {'str': 7755} |
| `memAvailableKb` | {'int': 7755} |
| `memTotalKb` | {'int': 7755} |
| `otherPssKb` | {'int': 7755} |
| `processes` | {'int': 7755} |
| `pssFallbackProcesses` | {'int': 7755} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7755} |
| `boundedLogPssKb` | {'int': 7755} |
| `boxNodeOtherPssKb` | {'int': 7755} |
| `cookiePersistPssKb` | {'int': 7755} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7755} |
| `execDaemonWindowProcesses` | {'int': 7755} |
| `execDaemonWindowPssKb` | {'int': 7755} |
| `kind` | {'str': 7755} |
| `playwrightServerPssKb` | {'int': 7755} |
| `playwrightWorkerPssKb` | {'int': 7755} |
| `sandHostPssKb` | {'int': 7755} |
| `sessionSyncPssKb` | {'int': 7755} |
| `supervisorPssKb` | {'int': 7755} |
| `uaGovernorPssKb` | {'int': 7755} |
| `unrecognizedNodeProcesses` | {'int': 7755} |
| `unrecognizedNodePssKb` | {'int': 7755} |
| `webBotAuthPssKb` | {'int': 7755} |
| `windowRouterPssKb` | {'int': 7755} |
| `xfcePanelPssKb` | {'int': 7755} |
| `xvfbPssKb` | {'int': 7755} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1727} |
| `kind` | {'str': 1727} |
| `source` | {'str': 1727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7755 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-15 17:12:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2783988 lines=6110
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2715 |
| `process_role_sample` | 2715 |
| `store_fuse_start` | 670 |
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
| `chromeBrowserPssKb` | {'int': 2715} |
| `chromeGpuPssKb` | {'int': 2715} |
| `chromeOtherPssKb` | {'int': 2715} |
| `chromeProcesses` | {'int': 2715} |
| `chromeProfiles` | {'int': 2715} |
| `chromeRendererMaxPssKb` | {'int': 2715} |
| `chromeRendererPssKb` | {'int': 2715} |
| `chromeRenderers` | {'int': 2715} |
| `chromeTabs` | {'int': 2715} |
| `chromeTabsProbedProfiles` | {'int': 2715} |
| `chromeUtilityPssKb` | {'int': 2715} |
| `desktopPssKb` | {'int': 2715} |
| `hostPssKb` | {'int': 2715} |
| `kind` | {'str': 2715} |
| `memAvailableKb` | {'int': 2715} |
| `memTotalKb` | {'int': 2715} |
| `otherPssKb` | {'int': 2715} |
| `processes` | {'int': 2715} |
| `pssFallbackProcesses` | {'int': 2715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2715} |
| `boundedLogPssKb` | {'int': 2715} |
| `boxNodeOtherPssKb` | {'int': 2715} |
| `cookiePersistPssKb` | {'int': 2715} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2715} |
| `execDaemonWindowProcesses` | {'int': 2715} |
| `execDaemonWindowPssKb` | {'int': 2715} |
| `kind` | {'str': 2715} |
| `playwrightServerPssKb` | {'int': 2715} |
| `playwrightWorkerPssKb` | {'int': 2715} |
| `sandHostPssKb` | {'int': 2715} |
| `sessionSyncPssKb` | {'int': 2715} |
| `supervisorPssKb` | {'int': 2715} |
| `uaGovernorPssKb` | {'int': 2715} |
| `unrecognizedNodeProcesses` | {'int': 2715} |
| `unrecognizedNodePssKb` | {'int': 2715} |
| `webBotAuthPssKb` | {'int': 2715} |
| `windowRouterPssKb` | {'int': 2715} |
| `xfcePanelPssKb` | {'int': 2715} |
| `xvfbPssKb` | {'int': 2715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 670} |
| `kind` | {'str': 670} |
| `source` | {'str': 670} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

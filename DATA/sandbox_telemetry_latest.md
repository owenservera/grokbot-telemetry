# sandbox_telemetry_parse — 2026-12-23 05:59:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8274176 lines=17945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8071 |
| `process_role_sample` | 8071 |
| `store_fuse_start` | 1791 |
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
| `chromeBrowserPssKb` | {'int': 8071} |
| `chromeGpuPssKb` | {'int': 8071} |
| `chromeOtherPssKb` | {'int': 8071} |
| `chromeProcesses` | {'int': 8071} |
| `chromeProfiles` | {'int': 8071} |
| `chromeRendererMaxPssKb` | {'int': 8071} |
| `chromeRendererPssKb` | {'int': 8071} |
| `chromeRenderers` | {'int': 8071} |
| `chromeTabs` | {'int': 8071} |
| `chromeTabsProbedProfiles` | {'int': 8071} |
| `chromeUtilityPssKb` | {'int': 8071} |
| `desktopPssKb` | {'int': 8071} |
| `hostPssKb` | {'int': 8071} |
| `kind` | {'str': 8071} |
| `memAvailableKb` | {'int': 8071} |
| `memTotalKb` | {'int': 8071} |
| `otherPssKb` | {'int': 8071} |
| `processes` | {'int': 8071} |
| `pssFallbackProcesses` | {'int': 8071} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8071} |
| `boundedLogPssKb` | {'int': 8071} |
| `boxNodeOtherPssKb` | {'int': 8071} |
| `cookiePersistPssKb` | {'int': 8071} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8071} |
| `execDaemonWindowProcesses` | {'int': 8071} |
| `execDaemonWindowPssKb` | {'int': 8071} |
| `kind` | {'str': 8071} |
| `playwrightServerPssKb` | {'int': 8071} |
| `playwrightWorkerPssKb` | {'int': 8071} |
| `sandHostPssKb` | {'int': 8071} |
| `sessionSyncPssKb` | {'int': 8071} |
| `supervisorPssKb` | {'int': 8071} |
| `uaGovernorPssKb` | {'int': 8071} |
| `unrecognizedNodeProcesses` | {'int': 8071} |
| `unrecognizedNodePssKb` | {'int': 8071} |
| `webBotAuthPssKb` | {'int': 8071} |
| `windowRouterPssKb` | {'int': 8071} |
| `xfcePanelPssKb` | {'int': 8071} |
| `xvfbPssKb` | {'int': 8071} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8071 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

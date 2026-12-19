# sandbox_telemetry_parse — 2026-12-19 05:55:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6527696 lines=14164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6368 |
| `process_role_sample` | 6368 |
| `store_fuse_start` | 1418 |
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
| `chromeBrowserPssKb` | {'int': 6368} |
| `chromeGpuPssKb` | {'int': 6368} |
| `chromeOtherPssKb` | {'int': 6368} |
| `chromeProcesses` | {'int': 6368} |
| `chromeProfiles` | {'int': 6368} |
| `chromeRendererMaxPssKb` | {'int': 6368} |
| `chromeRendererPssKb` | {'int': 6368} |
| `chromeRenderers` | {'int': 6368} |
| `chromeTabs` | {'int': 6368} |
| `chromeTabsProbedProfiles` | {'int': 6368} |
| `chromeUtilityPssKb` | {'int': 6368} |
| `desktopPssKb` | {'int': 6368} |
| `hostPssKb` | {'int': 6368} |
| `kind` | {'str': 6368} |
| `memAvailableKb` | {'int': 6368} |
| `memTotalKb` | {'int': 6368} |
| `otherPssKb` | {'int': 6368} |
| `processes` | {'int': 6368} |
| `pssFallbackProcesses` | {'int': 6368} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6368} |
| `boundedLogPssKb` | {'int': 6368} |
| `boxNodeOtherPssKb` | {'int': 6368} |
| `cookiePersistPssKb` | {'int': 6368} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6368} |
| `execDaemonWindowProcesses` | {'int': 6368} |
| `execDaemonWindowPssKb` | {'int': 6368} |
| `kind` | {'str': 6368} |
| `playwrightServerPssKb` | {'int': 6368} |
| `playwrightWorkerPssKb` | {'int': 6368} |
| `sandHostPssKb` | {'int': 6368} |
| `sessionSyncPssKb` | {'int': 6368} |
| `supervisorPssKb` | {'int': 6368} |
| `uaGovernorPssKb` | {'int': 6368} |
| `unrecognizedNodeProcesses` | {'int': 6368} |
| `unrecognizedNodePssKb` | {'int': 6368} |
| `webBotAuthPssKb` | {'int': 6368} |
| `windowRouterPssKb` | {'int': 6368} |
| `xfcePanelPssKb` | {'int': 6368} |
| `xvfbPssKb` | {'int': 6368} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1418} |
| `kind` | {'str': 1418} |
| `source` | {'str': 1418} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6368 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

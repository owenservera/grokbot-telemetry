# sandbox_telemetry_parse — 2026-12-21 19:55:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6863971 lines=14886
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6697 |
| `process_role_sample` | 6697 |
| `store_fuse_start` | 1480 |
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
| `chromeBrowserPssKb` | {'int': 6697} |
| `chromeGpuPssKb` | {'int': 6697} |
| `chromeOtherPssKb` | {'int': 6697} |
| `chromeProcesses` | {'int': 6697} |
| `chromeProfiles` | {'int': 6697} |
| `chromeRendererMaxPssKb` | {'int': 6697} |
| `chromeRendererPssKb` | {'int': 6697} |
| `chromeRenderers` | {'int': 6697} |
| `chromeTabs` | {'int': 6697} |
| `chromeTabsProbedProfiles` | {'int': 6697} |
| `chromeUtilityPssKb` | {'int': 6697} |
| `desktopPssKb` | {'int': 6697} |
| `hostPssKb` | {'int': 6697} |
| `kind` | {'str': 6697} |
| `memAvailableKb` | {'int': 6697} |
| `memTotalKb` | {'int': 6697} |
| `otherPssKb` | {'int': 6697} |
| `processes` | {'int': 6697} |
| `pssFallbackProcesses` | {'int': 6697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6697} |
| `boundedLogPssKb` | {'int': 6697} |
| `boxNodeOtherPssKb` | {'int': 6697} |
| `cookiePersistPssKb` | {'int': 6697} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6697} |
| `execDaemonWindowProcesses` | {'int': 6697} |
| `execDaemonWindowPssKb` | {'int': 6697} |
| `kind` | {'str': 6697} |
| `playwrightServerPssKb` | {'int': 6697} |
| `playwrightWorkerPssKb` | {'int': 6697} |
| `sandHostPssKb` | {'int': 6697} |
| `sessionSyncPssKb` | {'int': 6697} |
| `supervisorPssKb` | {'int': 6697} |
| `uaGovernorPssKb` | {'int': 6697} |
| `unrecognizedNodeProcesses` | {'int': 6697} |
| `unrecognizedNodePssKb` | {'int': 6697} |
| `webBotAuthPssKb` | {'int': 6697} |
| `windowRouterPssKb` | {'int': 6697} |
| `xfcePanelPssKb` | {'int': 6697} |
| `xvfbPssKb` | {'int': 6697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

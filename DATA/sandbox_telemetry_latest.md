# sandbox_telemetry_parse — 2026-12-21 21:26:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6935130 lines=15036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6767 |
| `process_role_sample` | 6767 |
| `store_fuse_start` | 1490 |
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
| `chromeBrowserPssKb` | {'int': 6767} |
| `chromeGpuPssKb` | {'int': 6767} |
| `chromeOtherPssKb` | {'int': 6767} |
| `chromeProcesses` | {'int': 6767} |
| `chromeProfiles` | {'int': 6767} |
| `chromeRendererMaxPssKb` | {'int': 6767} |
| `chromeRendererPssKb` | {'int': 6767} |
| `chromeRenderers` | {'int': 6767} |
| `chromeTabs` | {'int': 6767} |
| `chromeTabsProbedProfiles` | {'int': 6767} |
| `chromeUtilityPssKb` | {'int': 6767} |
| `desktopPssKb` | {'int': 6767} |
| `hostPssKb` | {'int': 6767} |
| `kind` | {'str': 6767} |
| `memAvailableKb` | {'int': 6767} |
| `memTotalKb` | {'int': 6767} |
| `otherPssKb` | {'int': 6767} |
| `processes` | {'int': 6767} |
| `pssFallbackProcesses` | {'int': 6767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6767} |
| `boundedLogPssKb` | {'int': 6767} |
| `boxNodeOtherPssKb` | {'int': 6767} |
| `cookiePersistPssKb` | {'int': 6767} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6767} |
| `execDaemonWindowProcesses` | {'int': 6767} |
| `execDaemonWindowPssKb` | {'int': 6767} |
| `kind` | {'str': 6767} |
| `playwrightServerPssKb` | {'int': 6767} |
| `playwrightWorkerPssKb` | {'int': 6767} |
| `sandHostPssKb` | {'int': 6767} |
| `sessionSyncPssKb` | {'int': 6767} |
| `supervisorPssKb` | {'int': 6767} |
| `uaGovernorPssKb` | {'int': 6767} |
| `unrecognizedNodeProcesses` | {'int': 6767} |
| `unrecognizedNodePssKb` | {'int': 6767} |
| `webBotAuthPssKb` | {'int': 6767} |
| `windowRouterPssKb` | {'int': 6767} |
| `xfcePanelPssKb` | {'int': 6767} |
| `xvfbPssKb` | {'int': 6767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

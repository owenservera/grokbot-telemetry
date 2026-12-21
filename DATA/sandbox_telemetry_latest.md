# sandbox_telemetry_parse — 2026-12-21 20:57:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6909832 lines=14984
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6742 |
| `process_role_sample` | 6742 |
| `store_fuse_start` | 1488 |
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
| `chromeBrowserPssKb` | {'int': 6742} |
| `chromeGpuPssKb` | {'int': 6742} |
| `chromeOtherPssKb` | {'int': 6742} |
| `chromeProcesses` | {'int': 6742} |
| `chromeProfiles` | {'int': 6742} |
| `chromeRendererMaxPssKb` | {'int': 6742} |
| `chromeRendererPssKb` | {'int': 6742} |
| `chromeRenderers` | {'int': 6742} |
| `chromeTabs` | {'int': 6742} |
| `chromeTabsProbedProfiles` | {'int': 6742} |
| `chromeUtilityPssKb` | {'int': 6742} |
| `desktopPssKb` | {'int': 6742} |
| `hostPssKb` | {'int': 6742} |
| `kind` | {'str': 6742} |
| `memAvailableKb` | {'int': 6742} |
| `memTotalKb` | {'int': 6742} |
| `otherPssKb` | {'int': 6742} |
| `processes` | {'int': 6742} |
| `pssFallbackProcesses` | {'int': 6742} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6742} |
| `boundedLogPssKb` | {'int': 6742} |
| `boxNodeOtherPssKb` | {'int': 6742} |
| `cookiePersistPssKb` | {'int': 6742} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6742} |
| `execDaemonWindowProcesses` | {'int': 6742} |
| `execDaemonWindowPssKb` | {'int': 6742} |
| `kind` | {'str': 6742} |
| `playwrightServerPssKb` | {'int': 6742} |
| `playwrightWorkerPssKb` | {'int': 6742} |
| `sandHostPssKb` | {'int': 6742} |
| `sessionSyncPssKb` | {'int': 6742} |
| `supervisorPssKb` | {'int': 6742} |
| `uaGovernorPssKb` | {'int': 6742} |
| `unrecognizedNodeProcesses` | {'int': 6742} |
| `unrecognizedNodePssKb` | {'int': 6742} |
| `webBotAuthPssKb` | {'int': 6742} |
| `windowRouterPssKb` | {'int': 6742} |
| `xfcePanelPssKb` | {'int': 6742} |
| `xvfbPssKb` | {'int': 6742} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1488} |
| `kind` | {'str': 1488} |
| `source` | {'str': 1488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6742 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-14 23:50:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2040643 lines=4492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1992 |
| `process_role_sample` | 1992 |
| `store_fuse_start` | 500 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1992} |
| `chromeGpuPssKb` | {'int': 1992} |
| `chromeOtherPssKb` | {'int': 1992} |
| `chromeProcesses` | {'int': 1992} |
| `chromeProfiles` | {'int': 1992} |
| `chromeRendererMaxPssKb` | {'int': 1992} |
| `chromeRendererPssKb` | {'int': 1992} |
| `chromeRenderers` | {'int': 1992} |
| `chromeTabs` | {'int': 1992} |
| `chromeTabsProbedProfiles` | {'int': 1992} |
| `chromeUtilityPssKb` | {'int': 1992} |
| `desktopPssKb` | {'int': 1992} |
| `hostPssKb` | {'int': 1992} |
| `kind` | {'str': 1992} |
| `memAvailableKb` | {'int': 1992} |
| `memTotalKb` | {'int': 1992} |
| `otherPssKb` | {'int': 1992} |
| `processes` | {'int': 1992} |
| `pssFallbackProcesses` | {'int': 1992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1992} |
| `boundedLogPssKb` | {'int': 1992} |
| `boxNodeOtherPssKb` | {'int': 1992} |
| `cookiePersistPssKb` | {'int': 1992} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1992} |
| `execDaemonWindowProcesses` | {'int': 1992} |
| `execDaemonWindowPssKb` | {'int': 1992} |
| `kind` | {'str': 1992} |
| `playwrightServerPssKb` | {'int': 1992} |
| `playwrightWorkerPssKb` | {'int': 1992} |
| `sandHostPssKb` | {'int': 1992} |
| `sessionSyncPssKb` | {'int': 1992} |
| `supervisorPssKb` | {'int': 1992} |
| `uaGovernorPssKb` | {'int': 1992} |
| `unrecognizedNodeProcesses` | {'int': 1992} |
| `unrecognizedNodePssKb` | {'int': 1992} |
| `webBotAuthPssKb` | {'int': 1992} |
| `windowRouterPssKb` | {'int': 1992} |
| `xfcePanelPssKb` | {'int': 1992} |
| `xvfbPssKb` | {'int': 1992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 500} |
| `kind` | {'str': 500} |
| `source` | {'str': 500} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-22 01:28:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7104851 lines=15405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6933 |
| `process_role_sample` | 6933 |
| `store_fuse_start` | 1527 |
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
| `chromeBrowserPssKb` | {'int': 6933} |
| `chromeGpuPssKb` | {'int': 6933} |
| `chromeOtherPssKb` | {'int': 6933} |
| `chromeProcesses` | {'int': 6933} |
| `chromeProfiles` | {'int': 6933} |
| `chromeRendererMaxPssKb` | {'int': 6933} |
| `chromeRendererPssKb` | {'int': 6933} |
| `chromeRenderers` | {'int': 6933} |
| `chromeTabs` | {'int': 6933} |
| `chromeTabsProbedProfiles` | {'int': 6933} |
| `chromeUtilityPssKb` | {'int': 6933} |
| `desktopPssKb` | {'int': 6933} |
| `hostPssKb` | {'int': 6933} |
| `kind` | {'str': 6933} |
| `memAvailableKb` | {'int': 6933} |
| `memTotalKb` | {'int': 6933} |
| `otherPssKb` | {'int': 6933} |
| `processes` | {'int': 6933} |
| `pssFallbackProcesses` | {'int': 6933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6933} |
| `boundedLogPssKb` | {'int': 6933} |
| `boxNodeOtherPssKb` | {'int': 6933} |
| `cookiePersistPssKb` | {'int': 6933} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6933} |
| `execDaemonWindowProcesses` | {'int': 6933} |
| `execDaemonWindowPssKb` | {'int': 6933} |
| `kind` | {'str': 6933} |
| `playwrightServerPssKb` | {'int': 6933} |
| `playwrightWorkerPssKb` | {'int': 6933} |
| `sandHostPssKb` | {'int': 6933} |
| `sessionSyncPssKb` | {'int': 6933} |
| `supervisorPssKb` | {'int': 6933} |
| `uaGovernorPssKb` | {'int': 6933} |
| `unrecognizedNodeProcesses` | {'int': 6933} |
| `unrecognizedNodePssKb` | {'int': 6933} |
| `webBotAuthPssKb` | {'int': 6933} |
| `windowRouterPssKb` | {'int': 6933} |
| `xfcePanelPssKb` | {'int': 6933} |
| `xvfbPssKb` | {'int': 6933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1527} |
| `kind` | {'str': 1527} |
| `source` | {'str': 1527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

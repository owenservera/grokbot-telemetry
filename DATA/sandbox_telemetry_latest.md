# sandbox_telemetry_parse — 2026-12-16 01:16:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3148387 lines=6892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3070 |
| `process_role_sample` | 3070 |
| `store_fuse_start` | 742 |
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
| `chromeBrowserPssKb` | {'int': 3070} |
| `chromeGpuPssKb` | {'int': 3070} |
| `chromeOtherPssKb` | {'int': 3070} |
| `chromeProcesses` | {'int': 3070} |
| `chromeProfiles` | {'int': 3070} |
| `chromeRendererMaxPssKb` | {'int': 3070} |
| `chromeRendererPssKb` | {'int': 3070} |
| `chromeRenderers` | {'int': 3070} |
| `chromeTabs` | {'int': 3070} |
| `chromeTabsProbedProfiles` | {'int': 3070} |
| `chromeUtilityPssKb` | {'int': 3070} |
| `desktopPssKb` | {'int': 3070} |
| `hostPssKb` | {'int': 3070} |
| `kind` | {'str': 3070} |
| `memAvailableKb` | {'int': 3070} |
| `memTotalKb` | {'int': 3070} |
| `otherPssKb` | {'int': 3070} |
| `processes` | {'int': 3070} |
| `pssFallbackProcesses` | {'int': 3070} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3070} |
| `boundedLogPssKb` | {'int': 3070} |
| `boxNodeOtherPssKb` | {'int': 3070} |
| `cookiePersistPssKb` | {'int': 3070} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3070} |
| `execDaemonWindowProcesses` | {'int': 3070} |
| `execDaemonWindowPssKb` | {'int': 3070} |
| `kind` | {'str': 3070} |
| `playwrightServerPssKb` | {'int': 3070} |
| `playwrightWorkerPssKb` | {'int': 3070} |
| `sandHostPssKb` | {'int': 3070} |
| `sessionSyncPssKb` | {'int': 3070} |
| `supervisorPssKb` | {'int': 3070} |
| `uaGovernorPssKb` | {'int': 3070} |
| `unrecognizedNodeProcesses` | {'int': 3070} |
| `unrecognizedNodePssKb` | {'int': 3070} |
| `webBotAuthPssKb` | {'int': 3070} |
| `windowRouterPssKb` | {'int': 3070} |
| `xfcePanelPssKb` | {'int': 3070} |
| `xvfbPssKb` | {'int': 3070} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 742} |
| `kind` | {'str': 742} |
| `source` | {'str': 742} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3070 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-19 03:14:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6415125 lines=13918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6258 |
| `process_role_sample` | 6258 |
| `store_fuse_start` | 1392 |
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
| `chromeBrowserPssKb` | {'int': 6258} |
| `chromeGpuPssKb` | {'int': 6258} |
| `chromeOtherPssKb` | {'int': 6258} |
| `chromeProcesses` | {'int': 6258} |
| `chromeProfiles` | {'int': 6258} |
| `chromeRendererMaxPssKb` | {'int': 6258} |
| `chromeRendererPssKb` | {'int': 6258} |
| `chromeRenderers` | {'int': 6258} |
| `chromeTabs` | {'int': 6258} |
| `chromeTabsProbedProfiles` | {'int': 6258} |
| `chromeUtilityPssKb` | {'int': 6258} |
| `desktopPssKb` | {'int': 6258} |
| `hostPssKb` | {'int': 6258} |
| `kind` | {'str': 6258} |
| `memAvailableKb` | {'int': 6258} |
| `memTotalKb` | {'int': 6258} |
| `otherPssKb` | {'int': 6258} |
| `processes` | {'int': 6258} |
| `pssFallbackProcesses` | {'int': 6258} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6258} |
| `boundedLogPssKb` | {'int': 6258} |
| `boxNodeOtherPssKb` | {'int': 6258} |
| `cookiePersistPssKb` | {'int': 6258} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6258} |
| `execDaemonWindowProcesses` | {'int': 6258} |
| `execDaemonWindowPssKb` | {'int': 6258} |
| `kind` | {'str': 6258} |
| `playwrightServerPssKb` | {'int': 6258} |
| `playwrightWorkerPssKb` | {'int': 6258} |
| `sandHostPssKb` | {'int': 6258} |
| `sessionSyncPssKb` | {'int': 6258} |
| `supervisorPssKb` | {'int': 6258} |
| `uaGovernorPssKb` | {'int': 6258} |
| `unrecognizedNodeProcesses` | {'int': 6258} |
| `unrecognizedNodePssKb` | {'int': 6258} |
| `webBotAuthPssKb` | {'int': 6258} |
| `windowRouterPssKb` | {'int': 6258} |
| `xfcePanelPssKb` | {'int': 6258} |
| `xvfbPssKb` | {'int': 6258} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1392} |
| `kind` | {'str': 1392} |
| `source` | {'str': 1392} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6258 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

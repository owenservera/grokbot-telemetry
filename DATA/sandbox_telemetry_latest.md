# sandbox_telemetry_parse — 2026-12-17 12:23:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4734233 lines=10283
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4616 |
| `process_role_sample` | 4616 |
| `store_fuse_start` | 1041 |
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
| `chromeBrowserPssKb` | {'int': 4616} |
| `chromeGpuPssKb` | {'int': 4616} |
| `chromeOtherPssKb` | {'int': 4616} |
| `chromeProcesses` | {'int': 4616} |
| `chromeProfiles` | {'int': 4616} |
| `chromeRendererMaxPssKb` | {'int': 4616} |
| `chromeRendererPssKb` | {'int': 4616} |
| `chromeRenderers` | {'int': 4616} |
| `chromeTabs` | {'int': 4616} |
| `chromeTabsProbedProfiles` | {'int': 4616} |
| `chromeUtilityPssKb` | {'int': 4616} |
| `desktopPssKb` | {'int': 4616} |
| `hostPssKb` | {'int': 4616} |
| `kind` | {'str': 4616} |
| `memAvailableKb` | {'int': 4616} |
| `memTotalKb` | {'int': 4616} |
| `otherPssKb` | {'int': 4616} |
| `processes` | {'int': 4616} |
| `pssFallbackProcesses` | {'int': 4616} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4616} |
| `boundedLogPssKb` | {'int': 4616} |
| `boxNodeOtherPssKb` | {'int': 4616} |
| `cookiePersistPssKb` | {'int': 4616} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4616} |
| `execDaemonWindowProcesses` | {'int': 4616} |
| `execDaemonWindowPssKb` | {'int': 4616} |
| `kind` | {'str': 4616} |
| `playwrightServerPssKb` | {'int': 4616} |
| `playwrightWorkerPssKb` | {'int': 4616} |
| `sandHostPssKb` | {'int': 4616} |
| `sessionSyncPssKb` | {'int': 4616} |
| `supervisorPssKb` | {'int': 4616} |
| `uaGovernorPssKb` | {'int': 4616} |
| `unrecognizedNodeProcesses` | {'int': 4616} |
| `unrecognizedNodePssKb` | {'int': 4616} |
| `webBotAuthPssKb` | {'int': 4616} |
| `windowRouterPssKb` | {'int': 4616} |
| `xfcePanelPssKb` | {'int': 4616} |
| `xvfbPssKb` | {'int': 4616} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1041} |
| `kind` | {'str': 1041} |
| `source` | {'str': 1041} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4616 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

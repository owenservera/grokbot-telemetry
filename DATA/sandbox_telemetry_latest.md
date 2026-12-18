# sandbox_telemetry_parse — 2026-12-18 23:51:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6264254 lines=13595
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6110 |
| `process_role_sample` | 6110 |
| `store_fuse_start` | 1365 |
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
| `chromeBrowserPssKb` | {'int': 6110} |
| `chromeGpuPssKb` | {'int': 6110} |
| `chromeOtherPssKb` | {'int': 6110} |
| `chromeProcesses` | {'int': 6110} |
| `chromeProfiles` | {'int': 6110} |
| `chromeRendererMaxPssKb` | {'int': 6110} |
| `chromeRendererPssKb` | {'int': 6110} |
| `chromeRenderers` | {'int': 6110} |
| `chromeTabs` | {'int': 6110} |
| `chromeTabsProbedProfiles` | {'int': 6110} |
| `chromeUtilityPssKb` | {'int': 6110} |
| `desktopPssKb` | {'int': 6110} |
| `hostPssKb` | {'int': 6110} |
| `kind` | {'str': 6110} |
| `memAvailableKb` | {'int': 6110} |
| `memTotalKb` | {'int': 6110} |
| `otherPssKb` | {'int': 6110} |
| `processes` | {'int': 6110} |
| `pssFallbackProcesses` | {'int': 6110} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6110} |
| `boundedLogPssKb` | {'int': 6110} |
| `boxNodeOtherPssKb` | {'int': 6110} |
| `cookiePersistPssKb` | {'int': 6110} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6110} |
| `execDaemonWindowProcesses` | {'int': 6110} |
| `execDaemonWindowPssKb` | {'int': 6110} |
| `kind` | {'str': 6110} |
| `playwrightServerPssKb` | {'int': 6110} |
| `playwrightWorkerPssKb` | {'int': 6110} |
| `sandHostPssKb` | {'int': 6110} |
| `sessionSyncPssKb` | {'int': 6110} |
| `supervisorPssKb` | {'int': 6110} |
| `uaGovernorPssKb` | {'int': 6110} |
| `unrecognizedNodeProcesses` | {'int': 6110} |
| `unrecognizedNodePssKb` | {'int': 6110} |
| `webBotAuthPssKb` | {'int': 6110} |
| `windowRouterPssKb` | {'int': 6110} |
| `xfcePanelPssKb` | {'int': 6110} |
| `xvfbPssKb` | {'int': 6110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1365} |
| `kind` | {'str': 1365} |
| `source` | {'str': 1365} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6110 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

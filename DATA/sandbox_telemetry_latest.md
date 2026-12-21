# sandbox_telemetry_parse — 2026-12-21 22:03:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6955695 lines=15082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6787 |
| `process_role_sample` | 6787 |
| `store_fuse_start` | 1496 |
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
| `chromeBrowserPssKb` | {'int': 6787} |
| `chromeGpuPssKb` | {'int': 6787} |
| `chromeOtherPssKb` | {'int': 6787} |
| `chromeProcesses` | {'int': 6787} |
| `chromeProfiles` | {'int': 6787} |
| `chromeRendererMaxPssKb` | {'int': 6787} |
| `chromeRendererPssKb` | {'int': 6787} |
| `chromeRenderers` | {'int': 6787} |
| `chromeTabs` | {'int': 6787} |
| `chromeTabsProbedProfiles` | {'int': 6787} |
| `chromeUtilityPssKb` | {'int': 6787} |
| `desktopPssKb` | {'int': 6787} |
| `hostPssKb` | {'int': 6787} |
| `kind` | {'str': 6787} |
| `memAvailableKb` | {'int': 6787} |
| `memTotalKb` | {'int': 6787} |
| `otherPssKb` | {'int': 6787} |
| `processes` | {'int': 6787} |
| `pssFallbackProcesses` | {'int': 6787} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6787} |
| `boundedLogPssKb` | {'int': 6787} |
| `boxNodeOtherPssKb` | {'int': 6787} |
| `cookiePersistPssKb` | {'int': 6787} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6787} |
| `execDaemonWindowProcesses` | {'int': 6787} |
| `execDaemonWindowPssKb` | {'int': 6787} |
| `kind` | {'str': 6787} |
| `playwrightServerPssKb` | {'int': 6787} |
| `playwrightWorkerPssKb` | {'int': 6787} |
| `sandHostPssKb` | {'int': 6787} |
| `sessionSyncPssKb` | {'int': 6787} |
| `supervisorPssKb` | {'int': 6787} |
| `uaGovernorPssKb` | {'int': 6787} |
| `unrecognizedNodeProcesses` | {'int': 6787} |
| `unrecognizedNodePssKb` | {'int': 6787} |
| `webBotAuthPssKb` | {'int': 6787} |
| `windowRouterPssKb` | {'int': 6787} |
| `xfcePanelPssKb` | {'int': 6787} |
| `xvfbPssKb` | {'int': 6787} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1496} |
| `kind` | {'str': 1496} |
| `source` | {'str': 1496} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6787 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

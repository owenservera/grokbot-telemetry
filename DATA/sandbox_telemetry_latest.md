# sandbox_telemetry_parse — 2026-12-22 07:36:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7361938 lines=15967
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7184 |
| `process_role_sample` | 7184 |
| `store_fuse_start` | 1587 |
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
| `chromeBrowserPssKb` | {'int': 7184} |
| `chromeGpuPssKb` | {'int': 7184} |
| `chromeOtherPssKb` | {'int': 7184} |
| `chromeProcesses` | {'int': 7184} |
| `chromeProfiles` | {'int': 7184} |
| `chromeRendererMaxPssKb` | {'int': 7184} |
| `chromeRendererPssKb` | {'int': 7184} |
| `chromeRenderers` | {'int': 7184} |
| `chromeTabs` | {'int': 7184} |
| `chromeTabsProbedProfiles` | {'int': 7184} |
| `chromeUtilityPssKb` | {'int': 7184} |
| `desktopPssKb` | {'int': 7184} |
| `hostPssKb` | {'int': 7184} |
| `kind` | {'str': 7184} |
| `memAvailableKb` | {'int': 7184} |
| `memTotalKb` | {'int': 7184} |
| `otherPssKb` | {'int': 7184} |
| `processes` | {'int': 7184} |
| `pssFallbackProcesses` | {'int': 7184} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7184} |
| `boundedLogPssKb` | {'int': 7184} |
| `boxNodeOtherPssKb` | {'int': 7184} |
| `cookiePersistPssKb` | {'int': 7184} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7184} |
| `execDaemonWindowProcesses` | {'int': 7184} |
| `execDaemonWindowPssKb` | {'int': 7184} |
| `kind` | {'str': 7184} |
| `playwrightServerPssKb` | {'int': 7184} |
| `playwrightWorkerPssKb` | {'int': 7184} |
| `sandHostPssKb` | {'int': 7184} |
| `sessionSyncPssKb` | {'int': 7184} |
| `supervisorPssKb` | {'int': 7184} |
| `uaGovernorPssKb` | {'int': 7184} |
| `unrecognizedNodeProcesses` | {'int': 7184} |
| `unrecognizedNodePssKb` | {'int': 7184} |
| `webBotAuthPssKb` | {'int': 7184} |
| `windowRouterPssKb` | {'int': 7184} |
| `xfcePanelPssKb` | {'int': 7184} |
| `xvfbPssKb` | {'int': 7184} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1587} |
| `kind` | {'str': 1587} |
| `source` | {'str': 1587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7184 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
